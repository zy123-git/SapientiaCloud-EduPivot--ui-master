<template>
  <canvas ref="canvasRef" class="webgl_7"></canvas>
</template>
  
<script setup>
  import { onMounted, onBeforeUnmount, ref } from 'vue';
  import { useRouter } from 'vue-router';
  import * as THREE from 'three';
  import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
  import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
  import { ModelClickHandler } from '@/utils/threeModelClickHandler';
  const modelClickHandler = new ModelClickHandler();
  const router = useRouter();

  let canvas = null;
  let renderer = null;
  let scene = null;
  let camera = null;
  let controls = null;
  let classroomModel = null;
  let loader = null;
  let classroomXLenght = 1;
  let classroomZLenght = 1;
  const zCount = 3;
  const instanceCount = 10; // 实例数量
  
  /**
   * 调试
   */
  //通过添加到对象的方式可以不用定义，适合一个对象中各个属性的添加，但变量名尽量简便
  const parameters = {};
  parameters.rotationSpeed = 0.0005;
  
  const initThree = () => {
    //窗口大小信息
    const sizes = {
      width: window.innerWidth,
      height: window.innerHeight,
    };
  
    /**
     * 场景环境设置
     */
    //画布
    canvas=document.querySelector('.webgl_7');
    // 场景
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x0a0a1a);
    
    /**
     * 相机
     */
     camera = new THREE.PerspectiveCamera(75, sizes.width / sizes.height, 0.1, 1000);
     camera.position.set(0, 2, 5); // 设置相机位置
     scene.add(camera);
     
    //相机控制
    controls = new OrbitControls(camera, canvas);
    controls.enableDamping = true;
    
    // 设置视角限制，确保用户视野始终聚焦在模型上
    // 1. 设置最小和最大距离限制，防止用户拉得太远或太近
    controls.minDistance = 2; // 最小距离
    controls.maxDistance = 6; // 最大距离
    
    // 2. 设置垂直旋转角度限制（弧度）
    // 0 表示可以完全向下看，Math.PI 表示可以完全向上看
    // 这里限制为稍微向下和向上的范围
    controls.minPolarAngle = Math.PI * 0.05; // 最小垂直角度（稍微向下看）
    controls.maxPolarAngle = Math.PI * 0.5; // 最大垂直角度（稍微向上看）
    
    // 3. 设置水平旋转角度限制（弧度）
    // 限制用户只能在一定范围内水平旋转，比如180度（Math.PI）范围
    controls.minAzimuthAngle = -Math.PI * 0.5; // 最左角度
    controls.maxAzimuthAngle = Math.PI * 0.5; // 最右角度
    
    // 4. 设置目标点，确保相机始终围绕模型中心旋转
    controls.target.set(0, 1, 0); // 将目标点设置为教室中心
    
    // 5. 限制平移范围（如果启用了平移）
    controls.screenSpacePanning = false; // 使用轨道式平移而非屏幕空间平移
    controls.maxPanDistance = 2; // 最大平移距离限制

    // 渲染器
    renderer = new THREE.WebGLRenderer({ canvas });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

    /**
     * 光照
     */
    // // 环境光
    // const ambientLight = new THREE.AmbientLight(0xffffff, 0.5);
    // scene.add(ambientLight);
    
    // // 平行光
    // const directionalLight = new THREE.DirectionalLight(0xffffff, 0.8);
    // directionalLight.position.set(5, 10, 7.5);
    // scene.add(directionalLight);

    const material = new THREE.MeshStandardMaterial({
      color: 0xe67e22,  // 温暖橙色
      metalness: 0.1,
      roughness: 0.7
    });

    
    /**
     * 加载教室模型
     */
    modelClickHandler.init(scene, camera, renderer.domElement);
    loader = new GLTFLoader();
    
    // 加载模型 - 顺序加载实现
    const loadModelsSequentially = async () => {
      try {
        // 加载第一个模型（教室）
        await new Promise((resolve, reject) => {
          loader.load(
            'src/assets/3Dmodel/classroom/classroomMiddle.gltf',
            (gltf) => {
              classroomModel = gltf.scene;
              console.log(classroomModel);
              // 调整模型大小和位置
              classroomModel.position.set(0, 0, 0);
              classroomModel.rotation.y = Math.PI / 2; // 根据需要调整旋转

              // 计算并输出模型尺寸
              const box = new THREE.Box3().setFromObject(classroomModel);
              const size = new THREE.Vector3();
              box.getSize(size);

              classroomXLenght = size.x;
              classroomZLenght = size.z;
              
              // 处理Blender中添加的点光源，转换为three.js标准
              classroomModel.traverse((child) => {
                // 检查是否为光源对象
                if (child.isLight) {
                  // 点光源增强处理
                  if (child.isPointLight) {
                    // 设置点光源的强度为0.2
                    child.intensity = 8;
                    // 设置合适的衰减
                    child.decay = 2;
                    // 增加光源范围
                    child.distance = Math.max(child.distance || 10, 15);
                    console.log('处理点光源:', child);
                  }
                }
              });

              /**
              * 射线选择
              */
              modelClickHandler.addClickListener(
                classroomModel,
                '大黑板',
                (element, event, intersection) => {
                  // 使用Vue Router跳转到'/html-forest'界面
                  router.push('/html-forest');
                }
              );

              scene.add(classroomModel);
              resolve(true);
            },
            (xhr) => {
              // console.log((xhr.loaded / xhr.total * 100) + '% loaded');
            },
            (error) => {
              console.error('An error happened', error);
              reject(error);
            }
          );
        });

        // 第一个模型加载完成后，加载第二个模型（桌椅）


        await new Promise((resolve, reject) => {
          loader.load(
            'src/assets/3Dmodel/desk_Chair/desk_Chair.glb',
            (gltf) => {
              const mesh = gltf.scene.children.find(child => child.isMesh);
              const geometry = mesh.geometry;

              const instancedMesh = new THREE.InstancedMesh(geometry, material, instanceCount);

              classroomZLenght-=1;
              
              // 为每个实例设置不同的位置和旋转
              const matrix = new THREE.Matrix4();
              for (let i = 0; i < instanceCount; i++) {
                // 计算位置
                const x = 1.5*Math.floor(i/zCount)-2;
                const y = 0.25;
                const z = 3 - classroomZLenght/zCount*(0.5 + i%zCount);

                // 更新矩阵
                matrix.compose(
                  new THREE.Vector3(x, y, z),
                  new THREE.Quaternion().setFromEuler(new THREE.Euler(0, Math.PI / 2, 0)),
                  new THREE.Vector3(1, 1, 1)
                );
                
                // 应用到实例
                instancedMesh.setMatrixAt(i, matrix);
              }
              instancedMesh.instanceMatrix.needsUpdate = true;

              // 添加到场景
              scene.add(instancedMesh);
              resolve(true);
            },
            undefined,
            (error) => {
              console.error('An error happened', error);
              reject(error);
            }
          );
        });
      } catch (error) {
        console.error('模型加载失败:', error);
      }
    };

    // 开始顺序加载模型
    loadModelsSequentially();
    
    /**
     * 窗口大小调整
     */
    window.addEventListener('resize', () => {
      // 更新尺寸
      sizes.width = window.innerWidth;
      sizes.height = window.innerHeight;
      
      // 更新相机
      camera.aspect = sizes.width / sizes.height;
      camera.updateProjectionMatrix();
      
      // 更新渲染器
      renderer.setSize(sizes.width, sizes.height);
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    });

  
    /**
     * 帧更新(动画)
     */
    const clock = new THREE.Clock();
    const tick = () => {
      const elapsedTime = clock.getElapsedTime();
      
      
      // 更新控制器
      controls.update();
      
      // 渲染
      renderer.render(scene, camera);
    
      // 继续调用 tick 函数
      requestAnimationFrame(tick);
    };
  
    // 启动动画循环
    tick();
  };
  
  onMounted(() => {
    initThree();
  });
  
  onBeforeUnmount(() => {
    // 清理点击处理器资源
    modelClickHandler.dispose();
  
    // 清理Three.js资源
    if (renderer) {
      renderer.dispose();
      renderer.domElement.remove();
    }
    
    // 清理场景中的对象
    if (scene) {
      scene.traverse((object) => {
        if (object.geometry) object.geometry.dispose();
        if (object.material) {
          if (Array.isArray(object.material)) {
            object.material.forEach((material) => material.dispose());
          } else {
            object.material.dispose();
          }
        }
      });
    }
    
    // 清理加载器
    if (loader) {
      if (loader.manager && typeof loader.manager.dispose === 'function') {
        loader.manager.dispose();
      }
    }
  });
  </script>
  