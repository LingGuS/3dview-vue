<script type="module" setup lang="ts">

  import { onMounted, onBeforeUnmount } from 'vue';
  // 1. 导入样式表（必需）
  import '@reall3d/reall3dviewer/dist/style.css';
  // 2. 导入查看器类
  import { Reall3dViewer } from '@reall3d/reall3dviewer';

  // 声明 viewer 变量，方便后续可能需要销毁它
  let viewer: Reall3dViewer | null = null;

  // 3. 在 onMounted 中初始化，确保 DOM 已经存在
  onMounted(() => {
    // 创建查看器
    viewer = new Reall3dViewer({
      root: '#gsviewer',
      debugMode: true,
      markMode: true,
      markType:'point'
     });
    
    // 4. 加载模型（注意路径变成了以 / 开头的绝对路径）
    viewer.addModel('/models/rubble/output/point_cloud.spx');
  });

</script>

<template>
  <div id="gsviewer"></div>
</template>
