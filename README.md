com.micinjector.hook.MainHook
<?<?xml version="1.0" encoding="utf-8"?>>
<表明xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <uses-permission android:name="android.permission.RECORD_AUDIO" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:requestLegacyExternalStorage="true"
        android:theme="@style/Theme.MicInjector"
        tools:targetApi="34">

        <activity
            android:name=".ui.MainActivity"
            android:exported="true"
            android:theme="@style/Theme.MicInjector">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".ui.FloatingWindowService"
            android:exported="false"
            android:foregroundServiceType="mediaPlayback" />

        <provider
            android:name=".config.ConfigProvider"
            android:authorities="com.micinjector.config"
            android:exported="false"
            android:grantUriPermissions="true" />

    </application>

</manifest>
package com.micinjector.hook;

import android.content.Context;
import android.media.AudioFormat;
import android.media.AudioRecord;
import android.os.Build;
import android.util.Log;

import com.micinjector.audio.AudioFileEngine;
import com.micinjector.audio.AudioSystemCaptureEngine;
import com.micinjector.config.ConfigManager;
import com.micinjector.config.ConfigProvider;

import java.io.File;
import java.lang.reflect.Method;

import de.robv.android.xposed.IXposedHookLoadPackage;
import de.robv.android.xposed.XC_MethodHook;
import de.robv.android.xposed.XC_MethodReplacement;
import de.robv.android.xposed.XposedBridge;
import de.robv.android.xposed.XposedHelpers;
import de.robv.android.xposed.callbacks.XC_LoadPackage;

public class MainHook implements IXposedHookLoadPackage {
    private static final String TAG = "MicInjector";

    private static AudioFileEngine audioFileEngine;
    private static AudioSystemCaptureEngine systemCaptureEngine;
    private static boolean isHookActive = false;
    private static String currentTargetPackage = null;

    private static volatile boolean shouldInjectAudio = false;
    private static Object audioRecordLock = new Object();

    @Override
    public void handleLoadPackage(XC_LoadPackage.LoadPackageParam lpparam) throws Throwable {
        if (lpparam.packageName.equals("com.micinjector")) {
            return;
        }

        Log.i(TAG, "Checking package: " + lpparam.packageName);

        try {
            syncConfigFromProvider();

            if (!ConfigManager.isEnabled) {
                return;
            }

            if (!ConfigManager.targetPackage.isEmpty() && !lpparam.packageName.equals(ConfigManager.targetPackage)) {
                return;
            }

            currentTargetPackage = lpparam.packageName;
            Log.i(TAG, "Hooking package: " + lpparam.packageName);

            hookAudioRecord(lpparam);
            hookAudioTrack(lpparam);

            isHookActive = true;

        } catch (Exception e) {
            Log.e(TAG, "Error hooking package " + lpparam.packageName + ": " + e.getMessage());
        }
    }

    private void syncConfigFromProvider() {
        try {
            Context ctx = XposedHelpers.getStaticObjectField(
                XposedHelpers.findClass("android.app.ActivityThread", null),
                "sCurrentActivityThread"
            );
            if (ctx != null) {
                Context appContext = (Context) XposedHelpers.callMethod(ctx, "getSystemContext");
                if (appContext != null) {
                    ConfigProvider.syncFromPrefs(appContext);
                }
            }
        } catch (Exception e) {
            Log.e(TAG, "Error syncing config: " + e.getMessage());
        }
    }

    private void hookAudioRecord(XC_LoadPackage.LoadPackageParam lpparam) {
        Class<?> audioRecordClass;
        try {
            audioRecordClass = XposedHelpers.findClass("android.media.AudioRecord", lpparam.classLoader);
        } catch (Exception e) {
            Log.e(TAG, "AudioRecord class not found");
            return;
        }

        XposedBridge.hookAllConstructors(audioRecordClass, new XC_MethodHook() {
            @Override
            protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                try {
                    AudioRecord record = (AudioRecord) param.thisObject;
                    int sampleRate = (int) param.args[1];
                    int channelConfig = (int) param.args[2];
                    int audioFormat = (int) param.args[3];
                    int bufferSizeInBytes = (int) param.args[4];

                    Log.i(TAG, "AudioRecord created: sampleRate=" + sampleRate +
                          ", channelConfig=" + channelConfig +
                          ", audioFormat=" + audioFormat +
                          ", bufferSize=" + bufferSizeInBytes);

                    if (shouldInjectAudio()) {
                        setupAudioInjection(record, sampleRate, channelConfig, audioFormat, bufferSizeInBytes);
                    }
                } catch (Exception e) {
                    Log.e(TAG, "Error in AudioRecord constructor hook: " + e.getMessage());
                }
            }
        });

        Method readMethod;
        try {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                readMethod = AudioRecord.class.getMethod("read", short[].class, int.class, int.class, int.class);
            } else {
                readMethod = AudioRecord.class.getMethod("read", short[].class, int.class, int.class);
            }
        } catch (Exception e) {
            Log.e(TAG, "AudioRecord read method not found");
            return;
        }

        XC_MethodHook readHook = new XC_MethodHook() {
            @Override
            protected XC_MethodHook.MethodHookParam beforeHookedMethod(MethodHookParam param) throws Throwable {
                if (!shouldInjectAudio()) {
                    return null;
                }

                short[] audioData = (short[]) param.args[0];
                int offset = (int) param.args[1];
                int length;

                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M && param.args.length > 3) {
                    length = (int) param.args[3];
                } else {
                    length = (int) param.args[2];
                }

                int samplesRead = injectAudioData(audioData, offset, length, sampleRate);

                param.setResult(samplesRead);
                return param;
            }
        };

        XposedBridge.hookMethod(readMethod, readHook);

        Method readByteMethod;
        try {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                readByteMethod = AudioRecord.class.getMethod("read", byte[].class, int.class, int.class, int.class);
            } else {
                readByteMethod = AudioRecord.class.getMethod("read", byte[].class, int.class, int.class);
            }
        } catch (Exception e) {
            Log.e(TAG, "AudioRecord read(byte[]) method not found");
            return;
        }

        XC_MethodHook readByteHook = new XC_MethodHook() {
            @Override
            protected XC_MethodHook.MethodHookParam beforeHookedMethod(MethodHookParam param) throws Throwable {
                if (!shouldInjectAudio()) {
                    return null;
                }

                byte[] audioData = (byte[]) param.args[0];
                int offset = (int) param.args[1];
                int length;

                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M && param.args.length > 3) {
                    length = (int) param.args[3];
                } else {
                    length = (int) param.args[2];
                }

                short[] shortBuffer = new short[length / 2];
                int samplesRead = injectAudioData(shortBuffer, 0, length / 2, sampleRate);

                if (samplesRead > 0) {
                    for (int i = 0; i < samplesRead; i++) {
                        short sample = shortBuffer[i];
                        audioData[offset + i * 2] = (byte) (sample & 0xFF);
                        audioData[offset + i * 2 + 1] = (byte) ((sample >> 8) & 0xFF);
                    }
                }

                param.setResult(samplesRead * 2);
                return param;
            }
        };

        XposedBridge.hookMethod(readByteMethod, readByteHook);
    }

    private int sampleRate;

    private void setupAudioInjection(AudioRecord record, int sampleRate, int channelConfig, int audioFormat, int bufferSizeInBytes) {
        this.sampleRate = sampleRate;
        shouldInjectAudio = true;

        if (ConfigManager.useSystemAudioCapture) {
            if (systemCaptureEngine == null) {
                systemCaptureEngine = new AudioSystemCaptureEngine();
            }
            systemCaptureEngine.startCapture();
        } else {
            if (audioFileEngine == null) {
                audioFileEngine = new AudioFileEngine();
            }
            audioFileEngine.setTargetFormat(sampleRate, channelConfig, audioFormat);
            audioFileEngine.setLoopMode(ConfigManager.isLoopMode);
            audioFileEngine.setVolume(ConfigManager.playbackVolume);
            audioFileEngine.loadAudio(ConfigManager.audioFilePath);
        }

        Log.i(TAG, "Audio injection setup complete");
    }

    private boolean shouldInjectAudio() {
        return shouldInjectAudio && isHookActive;
    }

    private int injectAudioData(short[] buffer, int offset, int length, int targetSampleRate) {
        if (ConfigManager.useSystemAudioCapture) {
            if (systemCaptureEngine != null && systemCaptureEngine.isCapturing()) {
                return systemCaptureEngine.readPcmData(buffer, offset, length);
            }
            return 0;
        } else {
            if (audioFileEngine != null && audioFileEngine.isLoaded()) {
                if (audioFileEngine.getTotalSamples() > 0 && audioFileEngine.getCurrentPosition() == 0) {
                    Log.i(TAG, "Starting audio file playback");
                }
                return audioFileEngine.readPcmData(buffer, offset, length);
            }
            return 0;
        }
    }

    private void hookAudioTrack(XC_LoadPackage.LoadPackageParam lpparam) {
        try {
            Class<?> audioTrackClass = XposedHelpers.findClass("android.media.AudioTrack", lpparam.classLoader);

            XposedBridge.hookAllConstructors(audioTrackClass, new XC_MethodHook() {
                @Override
                protected void afterHookedMethod(MethodHookParam param) throws Throwable {
                    Log.i(TAG, "AudioTrack created (for reference)");
                }
            });
        } catch (Exception e) {
            Log.e(TAG, "AudioTrack hook error: " + e.getMessage());
        }
    }

    public static void updateConfig(String targetPackage, String audioFilePath, boolean loopMode, int volume, boolean useSystemCapture) {
        try {
            ConfigManager.targetPackage = targetPackage;
            ConfigManager.audioFilePath = audioFilePath;
            ConfigManager.isLoopMode = loopMode;
            ConfigManager.playbackVolume = volume;
            ConfigManager.useSystemAudioCapture = useSystemCapture;

            if (audioFileEngine != null) {
                audioFileEngine.release();
                audioFileEngine = null;
            }

            if (systemCaptureEngine != null) {
                systemCaptureEngine.release();
                systemCaptureEngine = null;
            }

            shouldInjectAudio = false;

            Log.i(TAG, "Configuration updated");
        } catch (Exception e) {
            Log.e(TAG, "Error updating config: " + e.getMessage());
        }
    }

    public static void setEnabled(boolean enabled) {
        ConfigManager.isEnabled = enabled;
        if (!enabled) {
            shouldInjectAudio = false;
            if (audioFileEngine != null) {
                audioFileEngine.release();
                audioFileEngine = null;
            }
            if (systemCaptureEngine != null) {
                systemCaptureEngine.release();
                systemCaptureEngine = null;
            }
        }
        Log.i(TAG, "Module enabled: " + enabled);
    }

    public static void reloadAudioFile() {
        try {
            if (audioFileEngine != null) {
                audioFileEngine.release();
                audioFileEngine = null;
            }

            if (!ConfigManager.audioFilePath.isEmpty()) {
                audioFileEngine = new AudioFileEngine();
                audioFileEngine.setTargetFormat(sampleRate, AudioFormat.CHANNEL_IN_MONO, AudioFormat.ENCODING_PCM_16BIT);
                audioFileEngine.setLoopMode(ConfigManager.isLoopMode);
                audioFileEngine.setVolume(ConfigManager.playbackVolume);
                audioFileEngine.loadAudio(ConfigManager.audioFilePath);
                Log.i(TAG, "Audio file reloaded");
            }
        } catch (Exception e) {
            Log.e(TAG, "Error reloading audio file: " + e.getMessage());
        }
    }

    public static String getStatus() {
        StringBuilder status = new StringBuilder();
        status.append("Module: ").append(ConfigManager.isEnabled ? "Active" : "Disabled").append("\n");
        status.append("Target: ").append(ConfigManager.targetPackage.isEmpty() ? "All apps" : ConfigManager.targetPackage).append("\n");
        status.append("Source: ").append(ConfigManager.useSystemAudioCapture ? "System capture" : "File").append("\n");

        if (!ConfigManager.useSystemAudioCapture && audioFileEngine != null) {
            status.append("File: ").append(ConfigManager.audioFilePath).append("\n");
            status.append("Loaded: ").append(audioFileEngine.isLoaded() ? "Yes" : "No").append("\n");
            if (audioFileEngine.isLoaded()) {
                status.append("Progress: ").append(audioFileEngine.getCurrentPosition())
                      .append("/").append(audioFileEngine.getTotalSamples()).append("\n");
            }
        }

        if (ConfigManager.useSystemAudioCapture && systemCaptureEngine != null) {
            status.append("Capturing: ").append(systemCaptureEngine.isCapturing() ? "Yes" : "No").append("\n");
        }

        status.append("Volume: ").append(ConfigManager.playbackVolume).append("%").append("\n");
        status.append("Loop: ").append(ConfigManager.isLoopMode ? "On" : "Off").append("\n");

        return status.toString();
    }

    public static void cleanup() {
        shouldInjectAudio = false;
        if (audioFileEngine != null) {
            audioFileEngine.release();
            audioFileEngine = null;
        }
        if (systemCaptureEngine != null) {
            systemCaptureEngine.release();
            systemCaptureEngine = null;
        }
        isHookActive = false;
        currentTargetPackage = null;
        Log.i(TAG, "Cleanup complete");
    }
}
package com.micinjector.audio;

import android.media.AudioFormat;
import android.media.MediaCodec;
import android.media.MediaExtractor;
import android.media.MediaFormat;
import android.util.Log;

import java.io.File;
import java.io.RandomAccessFile;
import java.nio.ByteBuffer;
import java.nio.ByteOrder;

public class AudioFileEngine {
    private static final String TAG = "AudioFileEngine";
    private static final int SAMPLE_RATE = 44100;
    private static final int CHANNEL_CONFIG = AudioFormat.CHANNEL_IN_MONO;
    private static final int AUDIO_FORMAT = AudioFormat.ENCODING_PCM_16BIT;

    private String audioFilePath;
    private short[] pcmData;
    private int currentPosition = 0;
    private int totalSamples = 0;
    private boolean isLoaded = false;
    private boolean loopMode = true;
    private int volumePercent = 100;
    private int targetSampleRate = SAMPLE_RATE;
    private int targetChannelConfig = CHANNEL_CONFIG;
    private int targetAudioFormat = AUDIO_FORMAT;

    public AudioFileEngine() {
    }

    public boolean loadAudio(String filePath) {
        if (filePath == null || filePath.isEmpty()) {
            Log.e(TAG, "Invalid file path");
            return false;
        }

        File file = new File(filePath);
        if (!file.exists()) {
            Log.e(TAG, "File does not exist: " + filePath);
            return false;
        }

        try {
            if (filePath.toLowerCase().endsWith(".wav")) {
                return loadWavFile(filePath);
            } else {
                return loadMediaFile(filePath);
            }
        } catch (Exception e) {
            Log.e(TAG, "Error loading audio file: " + e.getMessage());
            return false;
        }
    }

    private boolean loadWavFile(String filePath) throws Exception {
        RandomAccessFile raf = new RandomAccessFile(filePath, "r");

        byte[] header = new byte[44];
        raf.read(header);

        ByteBuffer buffer = ByteBuffer.wrap(header);
        buffer.order(ByteOrder.LITTLE_ENDIAN);

        buffer.position(22);
        short numChannels = buffer.getShort();

        buffer.position(34);
        short bitsPerSample = buffer.getShort();

        buffer.position(40);
        int dataSize = buffer.readInt();

        int sampleRate = SAMPLE_RATE;
        try {
            buffer.position(24);
            sampleRate = buffer.getInt();
        } catch (Exception ignored) {}

        int bytesPerSample = bitsPerSample / 8;
        int numSamples = dataSize / bytesPerSample;

        byte[] audioBytes = new byte[dataSize];
        raf.read(audioBytes);
        raf.close();

        short[] mono16BitData = convertToMono16Bit(audioBytes, numChannels, bitsPerSample);
        this.pcmData = resample(mono16BitData, sampleRate, targetSampleRate);
        this.totalSamples = pcmData.length;
        this.currentPosition = 0;
        this.isLoaded = true;

        Log.i(TAG, "Loaded WAV: " + numSamples + " samples, " + sampleRate + "Hz -> " + targetSampleRate + "Hz");
        return true;
    }

    private short[] convertToMono16Bit(byte[] audioBytes, int numChannels, int bitsPerSample) {
        int numSamples = audioBytes.length / (numChannels * bitsPerSample / 8);
        short[] monoData = new short[numSamples];

        if (bitsPerSample == 16) {
            ByteBuffer buffer = ByteBuffer.wrap(audioBytes);
            buffer.order(ByteOrder.LITTLE_ENDIAN);
            ShortBuffer shortBuffer = buffer.asShortBuffer();

            if (numChannels == 1) {
                shortBuffer.get(monoData);
            } else {
                for (int i = 0; i < numSamples; i++) {
                    int sample = 0;
                    for (int c = 0; c < numChannels; c++) {
                        sample += shortBuffer.get();
                    }
                    monoData[i] = (short) (sample / numChannels);
                }
            }
        } else if (bitsPerSample == 8) {
            for (int i = 0; i < numSamples; i++) {
                int sample = 0;
                for (int c = 0; c < numChannels; c++) {
                    int idx = (i * numChannels + c);
                    sample += (audioBytes[idx] & 0xFF) - 128;
                }
                monoData[i] = (short) ((sample / numChannels) * 256);
            }
        }

        return monoData;
    }

    private short[] resample(short[] input, int inputRate, int outputRate) {
        if (inputRate == outputRate) {
            return input;
        }

        double ratio = (double) inputRate / outputRate;
        int outputLength = (int) (input.length / ratio);
        short[] output = new short[outputLength];

        for (int i = 0; i < outputLength; i++) {
            double srcIndex = i * ratio;
            int srcIndexInt = (int) srcIndex;
            double frac = srcIndex - srcIndexInt;

            if (srcIndexInt + 1 < input.length) {
                double sample = input[srcIndexInt] * (1 - frac) + input[srcIndexInt + 1] * frac;
                output[i] = (short) Math.max(-32768, Math.min(32767, sample));
            } else if (srcIndexInt < input.length) {
                output[i] = input[srcIndexInt];
            }
        }

        return output;
    }

    private boolean loadMediaFile(String filePath) {
        try {
            MediaExtractor extractor = new MediaExtractor();
            extractor.setDataSource(filePath);

            int audioTrackIndex = -1;
            for (int i = 0; i < extractor.getTrackCount(); i++) {
                MediaFormat format = extractor.getTrackFormat(i);
                String mime = format.getString(MediaFormat.KEY_MIME);
                if (mime != null && mime.startsWith("audio/")) {
                    audioTrackIndex = i;
                    break;
                }
            }

            if (audioTrackIndex == -1) {
                extractor.release();
                Log.e(TAG, "No audio track found");
                return false;
            }

            extractor.selectTrack(audioTrackIndex);
            MediaFormat format = extractor.getTrackFormat(audioTrackIndex);

            int sampleRate = format.containsKey(MediaFormat.KEY_SAMPLE_RATE) ?
                    format.getInteger(MediaFormat.KEY_SAMPLE_RATE) : SAMPLE_RATE;
            int channelCount = format.containsKey(MediaFormat.KEY_CHANNEL_COUNT) ?
                    format.getInteger(MediaFormat.KEY_CHANNEL_COUNT) : 1;

            MediaCodec codec = MediaCodec.createDecoderByType(format.getString(MediaFormat.KEY_MIME));
            codec.configure(format, null, null, 0);
            codec.start();

            ByteBuffer[] inputBuffers = codec.getInputBuffers();
            ByteBuffer[] outputBuffers = codec.getOutputBuffers();

            java.util.List<Short> pcmList = new java.util.ArrayList<>();
            MediaCodec.BufferInfo bufferInfo = new MediaCodec.BufferInfo();
            boolean inputDone = false;
            boolean outputDone = false;

            while (!outputDone) {
                if (!inputDone) {
                    int inputBufferIndex = codec.dequeueInputBuffer(10000);
                    if (inputBufferIndex >= 0) {
                        ByteBuffer inputBuffer = inputBuffers[inputBufferIndex];
                        int sampleSize = extractor.readSampleData(inputBuffer, 0);

                        if (sampleSize < 0) {
                            codec.queueInputBuffer(inputBufferIndex, 0, 0, 0, MediaCodec.BUFFER_FLAG_END_OF_STREAM);
                            inputDone = true;
                        } else {
                            codec.queueInputBuffer(inputBufferIndex, 0, sampleSize, extractor.getSampleTime(), 0);
                            extractor.advance();
                        }
                    }
                }

                int outputBufferIndex = codec.dequeueOutputBuffer(bufferInfo, 10000);
                if (outputBufferIndex >= 0) {
                    if ((bufferInfo.flags & MediaCodec.BUFFER_FLAG_END_OF_STREAM) != 0) {
                        outputDone = true;
                    } else if (bufferInfo.size > 0) {
                        ByteBuffer outputBuffer = outputBuffers[outputBufferIndex];
                        outputBuffer.position(bufferInfo.offset);
                        outputBuffer.limit(bufferInfo.offset + bufferInfo.size);

                        short[] samples = new short[bufferInfo.size / 2];
                        outputBuffer.asShortBuffer().get(samples);

                        if (channelCount > 1) {
                            short[] mono = new short[samples.length / channelCount];
                            for (int i = 0; i < mono.length; i++) {
                                int sum = 0;
                                for (int c = 0; c < channelCount; c++) {
                                    sum += samples[i * channelCount + c];
                                }
                                mono[i] = (short) (sum / channelCount);
                            }
                            for (short s : mono) pcmList.add(s);
                        } else {
                            for (short s : samples) pcmList.add(s);
                        }
                    }
                    codec.releaseOutputBuffer(outputBufferIndex, false);
                }
            }

            codec.stop();
            codec.release();
            extractor.release();

            this.pcmData = resample(pcmList.stream().mapToShort(s -> s).toArray(), sampleRate, targetSampleRate);
            this.totalSamples = pcmData.length;
            this.currentPosition = 0;
            this.isLoaded = true;

            Log.i(TAG, "Loaded media: " + totalSamples + " samples");
            return true;

        } catch (Exception e) {
            Log.e(TAG, "Error loading media file: " + e.getMessage());
            return false;
        }
    }

    public int readPcmData(short[] buffer, int offset, int length) {
        if (!isLoaded || pcmData == null) {
            return 0;
        }

        int samplesRead = 0;
        for (int i = 0; i < length && currentPosition < totalSamples; i++) {
            int sample = (pcmData[currentPosition] * volumePercent) / 100;
            buffer[offset + i] = (short) Math.max(-32768, Math.min(32767, sample));
            currentPosition++;
            samplesRead++;

            if (currentPosition >= totalSamples) {
                if (loopMode) {
                    currentPosition = 0;
                } else {
                    isLoaded = false;
                    return samplesRead;
                }
            }
        }

        return samplesRead;
    }

    public void reset() {
        currentPosition = 0;
    }

    public void setLoopMode(boolean enabled) {
        this.loopMode = enabled;
    }

    public boolean isLoopMode() {
        return loopMode;
    }

    public void setVolume(int percent) {
        this.volumePercent = Math.max(0, Math.min(100, percent));
    }

    public int getVolume() {
        return volumePercent;
    }

    public void setTargetFormat(int sampleRate, int channelConfig, int audioFormat) {
        this.targetSampleRate = sampleRate;
        this.targetChannelConfig = channelConfig;
        this.targetAudioFormat = audioFormat;
    }

    public boolean isLoaded() {
        return isLoaded;
    }

    public int getTotalSamples() {
        return totalSamples;
    }

    public int getCurrentPosition() {
        return currentPosition;
    }

    public String getLoadedFilePath() {
        return audioFilePath;
    }

    public void release() {
        if (pcmData != null) {
            short[] temp = pcmData;
            pcmData = null;
            temp = null;
        }
        isLoaded = false;
        currentPosition = 0;
        totalSamples = 0;
    }
}
package com.micinjector.config

object ConfigManager {
    const val PREF_NAME = "mic_injector_prefs"
    const val PREF_KEY_ENABLED = "module_enabled"
    const val PREF_KEY_TARGET_PACKAGE = "target_package"
    const val PREF_KEY_AUDIO_FILE = "audio_file_path"
    const val PREF_KEY_LOOP_MODE = "loop_mode"
    const val PREF_KEY_VOLUME = "playback_volume"
    const val PREF_KEY_USE_SYSTEM_AUDIO = "use_system_audio_capture"
    const val PREF_KEY_SHOW_FLOATING = "show_floating_window"

    const val DEFAULT_VOLUME = 100
    const val DEFAULT_LOOP_MODE = true
    const val DEFAULT_USE_SYSTEM_AUDIO = false

    var isEnabled: Boolean = true
    var targetPackage: String = ""
    var audioFilePath: String = ""
    var isLoopMode: Boolean = DEFAULT_LOOP_MODE
    var playbackVolume: Int = DEFAULT_VOLUME
    var useSystemAudioCapture: Boolean = DEFAULT_USE_SYSTEM_AUDIO
    var showFloatingWindow: Boolean = true

    fun reset() {
        isEnabled = true
        targetPackage = ""
        audioFilePath = ""
        isLoopMode = DEFAULT_LOOP_MODE
        playbackVolume = DEFAULT_VOLUME
        useSystemAudioCapture = DEFAULT_USE_SYSTEM_AUDIO
        showFloatingWindow = true
    }
}
package com.micinjector.config;

import android.content.ContentProvider;
import android.content.ContentValues;
import android.database.Cursor;
import android.database.MatrixCursor;
import android.net.Uri;

public class ConfigProvider extends ContentProvider {
    public static final String AUTHORITY = "com.micinjector.config";
    private static final String TABLE_CONFIG = "config";

    private static final java.util.Map<String, String> configValues = new java.util.concurrent.ConcurrentHashMap<>();

    public static final Uri CONTENT_URI = Uri.parse("content://" + AUTHORITY + "/" + TABLE_CONFIG);

    public static void syncFromPrefs(Context context) {
        try {
            SharedPreferences prefs = context.getSharedPreferences(ConfigManager.PREF_NAME, Context.MODE_PRIVATE);
            ConfigManager.isEnabled = prefs.getBoolean(ConfigManager.PREF_KEY_ENABLED, true);
            ConfigManager.targetPackage = prefs.getString(ConfigManager.PREF_KEY_TARGET_PACKAGE, "");
            ConfigManager.audioFilePath = prefs.getString(ConfigManager.PREF_KEY_AUDIO_FILE, "");
            ConfigManager.isLoopMode = prefs.getBoolean(ConfigManager.PREF_KEY_LOOP_MODE, ConfigManager.DEFAULT_LOOP_MODE);
            ConfigManager.playbackVolume = prefs.getInt(ConfigManager.PREF_KEY_VOLUME, ConfigManager.DEFAULT_VOLUME);
            ConfigManager.useSystemAudioCapture = prefs.getBoolean(ConfigManager.PREF_KEY_USE_SYSTEM_AUDIO, ConfigManager.DEFAULT_USE_SYSTEM_AUDIO);
            ConfigManager.showFloatingWindow = prefs.getBoolean(ConfigManager.PREF_KEY_SHOW_FLOATING, true);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    public static void syncToPrefs(Context context) {
        try {
            SharedPreferences prefs = context.getSharedPreferences(ConfigManager.PREF_NAME, Context.MODE_PRIVATE);
            prefs.edit()
                .putBoolean(ConfigManager.PREF_KEY_ENABLED, ConfigManager.isEnabled)
                .putString(ConfigManager.PREF_KEY_TARGET_PACKAGE, ConfigManager.targetPackage)
                .putString(ConfigManager.PREF_KEY_AUDIO_FILE, ConfigManager.audioFilePath)
                .putBoolean(ConfigManager.PREF_KEY_LOOP_MODE, ConfigManager.isLoopMode)
                .putInt(ConfigManager.PREF_KEY_VOLUME, ConfigManager.playbackVolume)
                .putBoolean(ConfigManager.PREF_KEY_USE_SYSTEM_AUDIO, ConfigManager.useSystemAudioCapture)
                .putBoolean(ConfigManager.PREF_KEY_SHOW_FLOATING, ConfigManager.showFloatingWindow)
                .apply();

            configValues.put(ConfigManager.PREF_KEY_ENABLED, String.valueOf(ConfigManager.isEnabled));
            configValues.put(ConfigManager.PREF_KEY_TARGET_PACKAGE, ConfigManager.targetPackage);
            configValues.put(ConfigManager.PREF_KEY_AUDIO_FILE, ConfigManager.audioFilePath);
            configValues.put(ConfigManager.PREF_KEY_LOOP_MODE, String.valueOf(ConfigManager.isLoopMode));
            configValues.put(ConfigManager.PREF_KEY_VOLUME, String.valueOf(ConfigManager.playbackVolume));
            configValues.put(ConfigManager.PREF_KEY_USE_SYSTEM_AUDIO, String.valueOf(ConfigManager.useSystemAudioCapture));
            configValues.put(ConfigManager.PREF_KEY_SHOW_FLOATING, String.valueOf(ConfigManager.showFloatingWindow));
        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    @Override
    public boolean onCreate() {
        return true;
    }

    @Override
    public Cursor query(Uri uri, String[] projection, String selection, String[] selectionArgs, String sortOrder) {
        MatrixCursor cursor = new MatrixCursor(new String[]{"key", "value"});

        if (selection != null && selectionArgs != null) {
            for (String key : selectionArgs) {
                String value = configValues.get(key);
                if (value != null) {
                    cursor.addRow(new Object[]{key, value});
                }
            }
        } else {
            for (java.util.Map.Entry<String, String> entry : configValues.entrySet()) {
                cursor.addRow(new Object[]{entry.getKey(), entry.getValue()});
            }
        }

        return cursor;
    }

    @Override
    public String getType(Uri uri) {
        return "vnd.android.cursor.item/vnd." + AUTHORITY + "." + TABLE_CONFIG;
    }

    @Override
    public Uri insert(Uri uri, ContentValues values) {
        if (values != null && values.containsKey("key")) {
            String key = values.getAsString("key");
            String value = values.getAsString("value");
            if (key != null) {
                configValues.put(key, value != null ? value : "");
                getContext().getContentResolver().notifyChange(uri, null);
            }
        }
        return uri;
    }

    @Override
    public int delete(Uri uri, String selection, String[] selectionArgs) {
        int deleted = 0;
        if (selectionArgs != null) {
            for (String key : selectionArgs) {
                if (configValues.remove(key) != null) {
                    deleted++;
                }
            }
        }
        if (deleted > 0) {
            getContext().getContentResolver().notifyChange(uri, null);
        }
        return deleted;
    }

    @Override
    public int update(Uri uri, ContentValues values, String selection, String[] selectionArgs) {
        if (values != null && values.containsKey("key")) {
            String key = values.getAsString("key");
            String value = values.getAsString("value");
            if (key != null) {
                configValues.put(key, value != null ? value : "");
                getContext().getContentResolver().notifyChange(uri, null);
                return 1;
            }
        }
        return 0;
    }
}
package com.micinjector.config

import android.content.Context
import android.content.SharedPreferences

object PrefsHelper {
    private var prefs: SharedPreferences? = null

    fun init(context: Context) {
        prefs = context.getSharedPreferences(ConfigManager.PREF_NAME, Context.MODE_PRIVATE)
    }

    private fun getPrefs(): SharedPreferences {
        return prefs ?: throw IllegalStateException("PrefsHelper not initialized")
    }

    fun putString(context: Context, key: String, value: String) {
        init(context)
        getPrefs().edit().putString(key, value).apply()
    }

    fun getString(context: Context, key: String, defaultValue: String = ""): String {
        init(context)
        return getPrefs().getString(key, defaultValue) ?: defaultValue
    }

    fun putBoolean(context: Context, key: String, value: Boolean) {
        init(context)
        getPrefs().edit().putBoolean(key, value).apply()
    }

    fun getBoolean(context: Context, key: String, defaultValue: Boolean = false): Boolean {
        init(context)
        return getPrefs().getBoolean(key, defaultValue)
    }

    fun putInt(context: Context, key: String, value: Int) {
        init(context)
        getPrefs().edit().putInt(key, value).apply()
    }

    fun getInt(context: Context, key: String, defaultValue: Int = 0): Int {
        init(context)
        return getPrefs().getInt(key, defaultValue)
    }

    fun putLong(context: Context, key: String, value: Long) {
        init(context)
        getPrefs().edit().putLong(key, value).apply()
    }

    fun getLong(context: Context, key: String, defaultValue: Long = 0L): Long {
        init(context)
        return getPrefs().getLong(key, defaultValue)
    }

    fun remove(context: Context, key: String) {
        init(context)
        getPrefs().edit().remove(key).apply()
    }

    fun clear(context: Context) {
        init(context)
        getPrefs().edit().clear().apply()
    }

    fun contains(context: Context, key: String): Boolean {
        init(context)
        return getPrefs().contains(key)
    }
}
package com.micinjector.ui;

import android.Manifest;
import android.app.Activity;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.net.Uri;
import android.os.Build;
import android.os.Bundle;
import android.provider.Settings;
import android.view.View;
import android.widget.Button;
import android.widget.CompoundButton;
import android.widget.EditText;
import android.widget.Switch;
import android.widget.TextView;
import android.widget.Toast;

import androidx.activity.result.ActivityResultLauncher;
import androidx.activity.result.contract.ActivityResultContracts;
import androidx.appcompat.app.AlertDialog;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.app.ActivityCompat;
import androidx.core.content.ContextCompat;

import com.google.android.material.slider.Slider;
import com.micinjector.R;
import com.micinjector.config.ConfigManager;
import com.micinjector.config.ConfigProvider;
import com.micinjector.config.PrefsHelper;
import com.micinjector.hook.MainHook;

public class MainActivity extends AppCompatActivity {
    private static final int PERMISSION_REQUEST_CODE = 100;
    private static final int OVERLAY_PERMISSION_CODE = 101;

    private Switch switchModuleEnabled;
    private EditText editTargetPackage;
    private TextView textAudioFilePath;
    private Switch switchLoopMode;
    private Switch switchSystemCapture;
    private Switch switchFloatingWindow;
    private Slider sliderVolume;
    private TextView textVolumeValue;
    private Button btnSelectAudioFile;
    private Button btnStartFloating;
    private TextView textStatus;

    private ActivityResultLauncher<String> requestPermissionLauncher;
    private ActivityResultLauncher<Intent> filePickerLauncher;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        initActivityResultLaunchers();
        initViews();
        loadConfiguration();
        checkPermissions();
    }

    private void initActivityResultLaunchers() {
        requestPermissionLauncher = registerForActivityResult(
            new ActivityResultContracts.RequestPermission(),
            isGranted -> {
                if (isGranted) {
                    Toast.makeText(this, "Permission granted", Toast.LENGTH_SHORT).show();
                } else {
                    Toast.makeText(this, "Permission denied", Toast.LENGTH_SHORT).show();
                }
            }
        );

        filePickerLauncher = registerForActivityResult(
            new ActivityResultContracts.StartActivityForResult(),
            result -> {
                if (result.getResultCode() == Activity.RESULT_OK && result.getData() != null) {
                    Uri uri = result.getData().getData();
                    if (uri != null) {
                        handleAudioFileSelected(uri);
                    }
                }
            }
        );
    }

    private void initViews() {
        switchModuleEnabled = findViewById(R.id.switch_module_enabled);
        editTargetPackage = findViewById(R.id.edit_target_package);
        textAudioFilePath = findViewById(R.id.text_audio_file_path);
        switchLoopMode = findViewById(R.id.switch_loop_mode);
        switchSystemCapture = findViewById(R.id.switch_system_capture);
        switchFloatingWindow = findViewById(R.id.switch_floating_window);
        sliderVolume = findViewById(R.id.slider_volume);
        textVolumeValue = findViewById(R.id.text_volume_value);
        btnSelectAudioFile = findViewById(R.id.btn_select_audio_file);
        btnStartFloating = findViewById(R.id.btn_start_floating);
        textStatus = findViewById(R.id.text_status);

        switchModuleEnabled.setOnCheckedChangeListener((buttonView, isChecked) -> {
            ConfigManager.isEnabled = isChecked;
            saveConfiguration();
            updateStatus();
        });

        editTargetPackage.setOnFocusChangeListener((v, hasFocus) -> {
            if (!hasFocus) {
                ConfigManager.targetPackage = editTargetPackage.getText().toString().trim();
                saveConfiguration();
            }
        });

        switchLoopMode.setOnCheckedChangeListener((buttonView, isChecked) -> {
            ConfigManager.isLoopMode = isChecked;
            saveConfiguration();
        });

        switchSystemCapture.setOnCheckedChangeListener((buttonView, isChecked) -> {
            ConfigManager.useSystemAudioCapture = isChecked;
            saveConfiguration();
            updateAudioFileVisibility();
        });

        switchFloatingWindow.setOnCheckedChangeListener((buttonView, isChecked) -> {
            ConfigManager.showFloatingWindow = isChecked;
            saveConfiguration();
        });

        sliderVolume.addOnChangeListener((slider, value, fromUser) -> {
            if (fromUser) {
                ConfigManager.playbackVolume = (int) value;
                textVolumeValue.setText((int) value + "%");
                saveConfiguration();
            }
        });

        btnSelectAudioFile.setOnClickListener(v -> selectAudioFile());
        btnStartFloating.setOnClickListener(v -> toggleFloatingWindow());
    }

    private void loadConfiguration() {
        ConfigProvider.syncFromPrefs(this);

        switchModuleEnabled.setChecked(ConfigManager.isEnabled);
        editTargetPackage.setText(ConfigManager.targetPackage);
        textAudioFilePath.setText(ConfigManager.audioFilePath.isEmpty() ? "No file selected" : ConfigManager.audioFilePath);
        switchLoopMode.setChecked(ConfigManager.isLoopMode);
        switchSystemCapture.setChecked(ConfigManager.useSystemAudioCapture);
        switchFloatingWindow.setChecked(ConfigManager.showFloatingWindow);
        sliderVolume.setValue(ConfigManager.playbackVolume);
        textVolumeValue.setText(ConfigManager.playbackVolume + "%");

        updateAudioFileVisibility();
        updateStatus();
    }

    private void saveConfiguration() {
        ConfigProvider.syncToPrefs(this);
    }

    private void updateAudioFileVisibility() {
        boolean useSystemCapture = switchSystemCapture.isChecked();
        textAudioFilePath.setVisibility(useSystemCapture ? View.GONE : View.VISIBLE);
        btnSelectAudioFile.setVisibility(useSystemCapture ? View.GONE : View.VISIBLE);
        textAudioFilePath.setText(useSystemCapture ? "System audio capture mode" :
            (ConfigManager.audioFilePath.isEmpty() ? "No file selected" : ConfigManager.audioFilePath));
    }

    private void updateStatus() {
        String status = MainHook.getStatus();
        textStatus.setText(status);
    }

    private void selectAudioFile() {
        Intent intent = new Intent(Intent.ACTION_OPEN_DOCUMENT);
        intent.addCategory(Intent.CATEGORY_OPENABLE);
        intent.setType("audio/*");

        String[] mimeTypes = {"audio/wav", "audio/mpeg", "audio/mp4", "audio/ogg",
                             "audio/flac", "audio/aac", "audio/x-matroska"};
        intent.putExtra(Intent.EXTRA_MIME_TYPES, mimeTypes);

        filePickerLauncher.launch(intent);
    }

    private void handleAudioFileSelected(Uri uri) {
        String filePath = FileUtils.copyToAppStorage(this, uri);
        if (filePath != null) {
            ConfigManager.audioFilePath = filePath;
            textAudioFilePath.setText(filePath);
            saveConfiguration();
            Toast.makeText(this, "Audio file loaded", Toast.LENGTH_SHORT).show();
            MainHook.reloadAudioFile();
        } else {
            Toast.makeText(this, "Failed to load audio file", Toast.LENGTH_SHORT).show();
        }
    }

    private void toggleFloatingWindow() {
        Intent serviceIntent = new Intent(this, FloatingWindowService.class);

        if (FloatingWindowService.isRunning()) {
            stopService(serviceIntent);
            btnStartFloating.setText("Start Floating Window");
            Toast.makeText(this, "Floating window closed", Toast.LENGTH_SHORT).show();
        } else {
            if (!Settings.canDrawOverlays(this)) {
                Intent overlayIntent = new Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                    Uri.parse("package:" + getPackageName()));
                startActivityForResult(overlayIntent, OVERLAY_PERMISSION_CODE);
                return;
            }

            startService(serviceIntent);
            btnStartFloating.setText("Close Floating Window");
            Toast.makeText(this, "Floating window started", Toast.LENGTH_SHORT).show();
        }
    }

    private void checkPermissions() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            if (ContextCompat.checkSelfPermission(this, Manifest.permission.POST_NOTIFICATIONS)
                    != PackageManager.PERMISSION_GRANTED) {
                ActivityCompat.requestPermissions(this,
                    new String[]{Manifest.permission.POST_NOTIFICATIONS},
                    PERMISSION_REQUEST_CODE);
            }
        }

        if (ContextCompat.checkSelfPermission(this, Manifest.permission.RECORD_AUDIO)
                != PackageManager.PERMISSION_GRANTED) {
            ActivityCompat.requestPermissions(this,
                new String[]{Manifest.permission.RECORD_AUDIO},
                PERMISSION_REQUEST_CODE);
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        updateStatus();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        saveConfiguration();
    }
}
package com.micinjector.ui;

import android.animation.ValueAnimator;
import android.app.Notification;
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.app.PendingIntent;
import android.app.Service;
import android.content.Context;
import android.content.Intent;
import android.graphics.Color;
import android.graphics.PixelFormat;
import android.os.Build;
import android.os.Handler;
import android.os.IBinder;
import android.os.Looper;
import android.view.Gravity;
import android.view.LayoutInflater;
import android.view.MotionEvent;
import android.view.View;
import android.view.WindowManager;
import android.widget.Button;
} 否则 {
} catch (ExcEption E) {  // 捕获所有异常
}
if (textProgress != null) {
public int onStartCommand(Intent intent, int flags, int startId) {

statusBuilder.append("Volume: ").append(ConfigManager.playbackVolume).append("%\n");

statusBuilder.append("Loop: ").append(ConfigManager.isLoopMode ? "ON" : "OFF");
if (!ConfigManager.useSystemAudioCapture) {
String status = MainHook.getStatus();
if (status.contains("Progress:")) {

String progressStr = status.substring(status.indexOf("Progress:") + 9);
progressStr = progressStr.substring(0, progressStr.indexOf("\n")).trim();
if (progressStr.contains("/")) {
String[] parts = progressStr.split("/");

    long current = Long.parseLong(parts[0].trim());
    private static WindowManager windowManager;
    private static View floatingView;

    private WindowManager.LayoutParams params;
    private Handler handler;
    private Runnable updateRunnable;
    private ProgressBar progressBar;
    private TextView textProgress;
    private ImageButton btnClose;

    @Override
    public void onCreate() {
        super.onCreate();
        isRunning = true;
        handler = new Handler(Looper.getMainLooper());

        createNotificationChannel();
        startForeground(NOTIFICATION_ID, createNotification());

        windowManager = (WindowManager) getSystemService(WINDOW_SERVICE);
        createFloatingWindow();
        startProgressUpdate();
    }

    private void createNotificationChannel() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    public int onStartCommand(Intent intent, int flags, int startId) {
                CHANNEL_ID,
    返回START_STICKY；
                NotificationManager.IMPORTANCE_LOW
            );
    public IBinder onBind（意图意图）{
    返回null；
    public void onDestroy() {
                manager.createNotificationChannel(channel);
            }
        }
    }

    isRunning = false;
    if (handler != null && updateRunnable != null) {
    if (floatingView != null && windowManager != null) {
    尝试 {

    }catch（忽略异常）{}
    floatingView = null;
            .setContentText("Tap to open settings")
            .setSmallIcon(R.drawable.ic_mic)
            .setContentIntent(pendingIntent)
            .setPriority(NotificationCompat.PRIORITY_LOW)
            .build();
    }

    if (textProgress != null) {
    public int onStartCommand(Intent intent, int flags, int startId) {

    StringBuilder statusBuilder = new StringBuilder();
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        );

    statusBuilder.append("Loop: ").append(ConfigManager.isLoopMode ? "ON" : "OFF");
    if (!ConfigManager.useSystemAudioCapture) {
    String status = MainHook.getStatus();

    if (status.contains("Progress:")) {
    字符串progressStr=status. substring（status.indexOf（“Progress：”）+9）；
    progressStr = progressStr.substring(0, progressStr.indexOf("\n")).trim();

        setupTouchListener();
        setupButtonListeners();

    if (progressStr.contains("/")) {
    }

    String[] parts = progressStr.split("/");
    long current = Long.parseLong(parts[0].trim());

        container.setOnTouchListener(new View.OnTouchListener() {
            private int initialX, initialY;
            private float initialTouchX, initialTouchY;

            @Override
            public boolean onTouch(View v, MotionEvent event) {
    private void createNotificationChannel() {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
    NotificationChannel channel = new NotificationChannel(
    “微射器服务”，
    statusBuilder.append("Module: ").append(ConfigManager.isEnabled ? "ON" : "OFF").append("\n");
    私有void createFloatingWindow（）{
    floatingView = LayoutInflater.from(this).inflate(R.layout.layout_floating_window, null);

    params = new WindowManager.LayoutParams(
    params.gravity = Gravity.TOP | Gravity.START;
    params.x = 50;
    params.y = 200;
    progressBar = floatingView.findViewById(R.id.progress_bar);
                }
    textProgress = floatingView.findViewById(R.id.text_progress);
            }
        });
    }

    btnClose = floatingView.findViewById(R.id.btn_close);
    windowManager.addView(floatingView, params);
            stopSelf();
        });
    }

    私有void setupTouchListener（）{
    LinearLayout container = floatingView.findViewById(R.id.floating_container);
            @Override
    container.setOnTouchListener(new View.OnTouchListener() {
                updateProgress();
    私有int initialX；
            }
        };
        handler.post(updateRunnable);
    }

    私有浮动initialTouchY；
    导入 android.widget.Button；

    导入 android.widget.ImageButton；
            ConfigProvider.syncFromPrefs(getApplicationContext());

    case MotionEvent.ACTION_DOWN:
    initialX = params.x;
    initialY = params.y;
    initialTouchX = event.getRawX();

    initialTouchY = event.getRawY();
    返回 true；
    case MotionEvent.ACTION_MOVE:
    params.x = initialX + (int) (event.getRawX() - initialTouchX);
                    }
    params.y = initialY + (int) (event.getRawY() - initialTouchY);
    windowManager.updateViewLayout(floatingView, params);
    返回 true；
                }

    返回 false；
    } 否则 {

                textStatus.setText(statusBuilder.toString());
            }

    } 否则 {
    statusBuilder.append("Loop: ").append(ConfigManager.isLoopMode ? "ON" : "OFF");
    if (!ConfigManager.useSystemAudioCapture) {
    String status = MainHook.getStatus();
    私有 void setupButtonListeners（）{@Override

    windowManager.updateViewLayout(floatingView, params);
    返回真；
    返回假的；
    私有 void setupButtonListeners（）{

    btnClose.setOnClickListener(v -> {
    私有 void startprogresupdate（）{
                            progressBar.setProgress(progress);
    } 否则 {
                        }
                    }
    导入android.widget.Button；
                    progressBar.setProgress(0);
                    textProgress.setText("Stopped");
                }
    运行（）{
                progressBar.setIndeterminate(true);
                textProgress.setText("Capturing...");
            }

    params.x = initialX + (int) (event.getRawX() - initialTouchX);
case MotionEvent.ACTION_DOWN:
floatingView = LayoutInflater.from(this).inflate(R.layout.layout_floating_window, null);
            }
        }
    }

    @Override
    运行（）{
    导入 android.widget.Button；
    }

    @Override
    导入 android.widget.ImageButton；
    私有 void setupButtonListeners（）{
btnClose.setOnClickListener(v -> {

私有 void startprogresupdate（）{[updateRunnable = new Runnable() {]运行（）{[0]后延迟（这个，100）；[params.x = initialX + (int) (event.getRawX() - initialTouchX);]params.y = initialY + (int) (event.getRawY() - initialTouchY);
initialTouchY = event.getRawY();
params.x = initialX + (int) (event.getRawX() - initialTouchX);

TextView textStatus = floatingView.findViewById(R.id.text_status);

if (textStatus != null) {[0].trim());
            handler.removeCallbacks(updateRunnable);
        }

    params.x = 50;
私有 int initialX；
私有浮动 initialTouchY；
返回假的；运行（）{
floatingView = LayoutInflater.from(this).inflate(R.layout.layout_floating_window, null);[1].trim());[0].trim());
