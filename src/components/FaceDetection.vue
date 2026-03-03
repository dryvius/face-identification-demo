<template>
  <div class="face-container">
    <h2>WebRTC 实时人脸识别</h2>
    <div class="video-wrapper">
      <video
        ref="videoRef"
        width="720"
        height="560"
        autoplay
        muted
        @play="handleVideoPlay"
      ></video>
      <canvas ref="canvasRef" class="overlay"></canvas>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import * as faceapi from 'face-api.js';

const videoRef = ref<HTMLVideoElement | null>(null);
const canvasRef = ref<HTMLCanvasElement | null>(null);
let detectionInterval: number | null = null;

// 1. 加载模型
const loadModels = async () => {
  const MODEL_URL = '/models';
  await Promise.all([
    faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL),
    faceapi.nets.faceLandmark68Net.loadFromUri(MODEL_URL),
    faceapi.nets.faceRecognitionNet.loadFromUri(MODEL_URL),
    faceapi.nets.faceExpressionNet.loadFromUri(MODEL_URL),
  ]);
  console.log('模型加载完成');
};

// 2. 启动摄像头 (WebRTC)
const startVideo = async () => {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: {} });
    if (videoRef.value) {
      videoRef.value.srcObject = stream;
    }
  } catch (err) {
    console.error("摄像头启动失败:", err);
  }
};

// 3. 实时检测绘制
const handleVideoPlay = () => {
  if (!videoRef.value || !canvasRef.value) return;

  // 根据视频尺寸调整画布
  const displaySize = { 
    width: videoRef.value.width, 
    height: videoRef.value.height 
  };
  faceapi.matchDimensions(canvasRef.value, displaySize);

  detectionInterval = window.setInterval(async () => {
    if (!videoRef.value) return;

    // 执行检测
    const detections = await faceapi
      .detectAllFaces(videoRef.value, new faceapi.TinyFaceDetectorOptions())
      .withFaceLandmarks()
      .withFaceExpressions();

    // 调整检测结果以匹配画布尺寸
    const resizedDetections = faceapi.resizeResults(detections, displaySize);

    // 清除上一帧绘制
    const ctx = canvasRef.value?.getContext('2d');
    ctx?.clearRect(0, 0, displaySize.width, displaySize.height);

    // 绘制结果
    faceapi.draw.drawDetections(canvasRef.value!, resizedDetections);
    faceapi.draw.drawFaceLandmarks(canvasRef.value!, resizedDetections);
    faceapi.draw.drawFaceExpressions(canvasRef.value!, resizedDetections);
  }, 100); // 每100毫秒检测一次
};

onMounted(async () => {
  await loadModels();
  await startVideo();
});

onUnmounted(() => {
  if (detectionInterval) clearInterval(detectionInterval);
});
</script>

<style scoped>
.face-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.video-wrapper {
  position: relative;
  display: flex;
  justify-content: center;
}

.overlay {
  position: absolute;
  top: 0;
  left: 0;
}

video {
  border-radius: 8px;
  background-color: #2c3e50;
}
</style>