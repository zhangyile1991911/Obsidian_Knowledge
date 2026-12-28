
```hlsl
Shader "Custom/FogStepTwo"
{
    Properties
    {
        [MainColor] _Color("Base Color", Color) = (1, 1, 1, 1)
        _Color2 ("Sub Color",Color) = (1,1,1,1)
  
        _Density ("Density",Float) = 1.0
        _NoiseTex ("Noise", 2D) = "white" {}
  
        _StepCount ("StepCount",Float) = 32
        _HeightOffset ("HeightOffset",Float) = 1.0
        _Vertical ("Vertical",Float) = 1.0
        _ScaleNoise ("ScaleNoise",Float) = 1.0
        _MoveSpeedNoise ("MoveSpeedNoise",Float) = 1.0
  
        _DistortTex ("_DistortTex",2D) = "white" {}
        _ScaleDistort ("ScaleDistort",Float) = 1.0
        _MoveSpeedDistort ("MoveSpeedDistort",Float) = 1.0
        _Distort ("_Distort",Float) = 1.0
  
        _Stretch ("_Stretch",Float) = 1.0
  
        _Offset ("_Offset",Float) = 1.0
        //取值范围在0-1之间
        _LerpCutoff ("_LerpCutoff",Float) = 1.0
        //边缘过度
        _Smoothness ("_Smoothness",Float) = 1.0
  
        _Cutoff ("_Cutoff",Float) = 1.0
  
        _StepJitter ("_StepJitter",Float) = 0.5
    }
  
    SubShader
    {
        Tags
        {
            "RenderPipeline" = "UniversalPipeline"
            "RenderType" = "Transparent"
            "Queue" = "Transparent"
        }
  
        HLSLINCLUDE
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/Core.hlsl"
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/ShaderVariablesFunctions.hlsl"
        //获取深度贴图
        #include "Packages/com.unity.render-pipelines.universal/ShaderLibrary/DeclareDepthTexture.hlsl"
  
        struct Attributes
        {
            float4 positionOS : POSITION;
            float2 uv : TEXCOORD0;
        };
  
        struct Varyings
        {
            float4 positionHCS : SV_POSITION;
            float3 positionOS : TEXCOORD0;
            float3 positionWS : TEXCOORD1;
        };
  
        float SampleDeviceDepth(float2 screenUV)
        {
            //SampleSceneDepth 返回 范围是 [0, 1]
            // float SampleSceneDepth(float2 uv)
            // {
            // return SAMPLE_TEXTURE2D_X(_CameraDepthTexture,sampler_CameraDepthTexture,UnityStereoTransformScreenSpaceTex(uv)).r;
            // }
            #if UNITY_REVERSED_Z //在D3D11/12、Metal、Vulkan、主机情况0 = 远 1 = 近
                return SampleSceneDepth(screenUV);
            #else
                return lerp(UNITY_NEAR_CLIP_VALUE,1.0,SampleSceneDepth(screenUV));
            #endif
        }
  
        bool RayBoxIntersect(float3 rayOrigin,float3 rayDirection,out float entryDistance,out float exitDistance)
        {
            float3 invDirection = 1 / rayDirection;
            float3 distanceToFrontWalls = (-0.5 - rayOrigin) * invDirection;
            float3 distanceToBackWalls = (0.5 - rayOrigin) * invDirection;
            float3 trueEntryPerAxis = min(distanceToFrontWalls,distanceToBackWalls);
            float3 trueExitPerAxis = max(distanceToFrontWalls,distanceToBackWalls);
            //进入的时候要找最大值，因为当x进入了 并不代表y和z也进入了
            entryDistance = max(max(trueEntryPerAxis.x,trueEntryPerAxis.y),trueEntryPerAxis.z);
            //同理，只要有一个轴上坐标离开了也就意味着整体离开了
            exitDistance = min(min(trueExitPerAxis.x,trueExitPerAxis.y),trueExitPerAxis.z);
            return exitDistance >= max(entryDistance,0.0);
        }
  
        float RandomWithScreenPosition(float2 pos)
        {
            return frac(sin(dot(pos.xy,float2(12.9898,78.233)))*43758.5453);
        }
  
        TEXTURE2D(_NoiseTex);
        SAMPLER(sampler_NoiseTex);
  
        TEXTURE2D(_DistortTex);
        SAMPLER(sampler_DistortTex);
  
        CBUFFER_START(UnityPerMaterial)
            half4 _Color;
            half4 _Color2;
            float _Density;
            float4 _NoiseTex_ST;
            float _StepCount;
            float _HeightOffset;
            float _Vertical;
            float _ScaleNoise;
            float _ScaleDistort;
            float _MoveSpeedNoise;
            float _MoveSpeedDistort;
            float _Distort;
            float _Stretch;
            float _Offset;
            float _LerpCutoff;
            float _Smoothness;
            float _Cutoff;
            float _StepJitter;
        CBUFFER_END
  
        ENDHLSL
  
        Pass
        {
            Name "Fog"
            ZWrite Off
            Blend One OneMinusSrcAlpha
            Cull Front //避免相机进入后被剔除
            ZTest Always
  
            HLSLPROGRAM
  
            #pragma vertex vert
            #pragma fragment frag
  
            Varyings vert(Attributes IN)
            {
                Varyings OUT;
                // struct VertexPositionInputs
                // {
                //     float3 positionWS;  // 世界空间位置（World Space）
                //     float3 positionVS;  // 观察空间位置（View Space）
                //     float4 positionCS;  // 齐次裁剪空间位置（Clip Space）
                //     float4 positionNDC; // 为计算屏幕 UV 准备的齐次坐标，仍需除以 w
                // };
                VertexPositionInputs posInputs = GetVertexPositionInputs(IN.positionOS.xyz);
                OUT.positionHCS = posInputs.positionCS;
                OUT.positionOS = IN.positionOS.xyz;
                OUT.positionWS = posInputs.positionWS.xyz;
                return OUT;
            }
  
            half4 frag(Varyings IN) : SV_Target
            {
                // UNITY_MATRIX_V[0] 相机的右方向，用世界坐标表示
                // UNITY_MATRIX_V[1] 相机的上方向，用世界坐标表示
                // UNITY_MATRIX_V[2] 相机的后方向，用世界坐标表示
                float3 cameraPosOS = TransformWorldToObject(_WorldSpaceCameraPos);

                float distanceToBoxEntry,distanceToBoxExit;
  
                //获取顶点在屏幕UV上的坐标
                float2 screenUV = GetNormalizedScreenSpaceUV(IN.positionHCS.xy);
                //拿到深度值，但这个时候还是[0-1]
                float deviceDepth = SampleDeviceDepth(screenUV);
                //将深度值从0-1转换回原来的世界坐标
                float3 sceneHitWS = ComputeWorldSpacePosition(screenUV,deviceDepth,UNITY_MATRIX_I_VP);
                //将深度值从0-1转换回原来的物体坐标
                float3 sceneHitOS = mul(unity_WorldToObject,float4(sceneHitWS,1.0)).xyz;
                //物体空间下从相机看向当前点的方向
                float3 rayDirOS = normalize(IN.positionOS - cameraPosOS);
                bool isIntersect = RayBoxIntersect(cameraPosOS,rayDirOS,distanceToBoxEntry,distanceToBoxExit);
                if(!isIntersect)
                {
                    discard;
                }
                //避免负数情况
                distanceToBoxEntry = max(distanceToBoxEntry,0.0);
                //sceneHitOS当前屏幕UV上采样到的世界坐标，sceneHitOS - cameraPosOS相机看向这个坐标的方向
                float sceneDepthOS = dot(sceneHitOS - cameraPosOS, rayDirOS);
                //
                distanceToBoxExit = min(distanceToBoxExit,sceneDepthOS);
                if(distanceToBoxExit <= distanceToBoxEntry)
                {
                    discard;
                }
                float distanceInBox = distanceToBoxExit - distanceToBoxEntry;
  
                float stepSize = distanceInBox / _StepCount;
                float visibility = 1;
                float3 clouds = 0;
                [loop]
                for(int s = 0;s < _StepCount;s++)
                {
                    float jitter = RandomWithScreenPosition(screenUV);
                    float randOffset = float(s) + lerp(0.5,jitter,_StepJitter);
                    float sliceDistance = distanceToBoxEntry + randOffset * stepSize;
                    float3 sliceOS = cameraPosOS + rayDirOS * sliceDistance;
                    float3 sliceWS = mul(unity_ObjectToWorld,float4(sliceOS,1.0)).xyz;
                    //使用世界坐标对噪点图采样
                    float2 movementDistore = _Time.x * _MoveSpeedNoise;
                    float2 distortUV = (sliceWS.xz * _ScaleDistort) - movementDistore;
                    float distort = SAMPLE_TEXTURE2D_LOD(_DistortTex,sampler_DistortTex,distortUV,0).r;
  
                    float2 movementNoise = _Time.x * _MoveSpeedNoise;
                    float2 noiseUV = (sliceWS.xz * _ScaleNoise) - movementNoise - (distort * _Distort);
                    float noise = SAMPLE_TEXTURE2D_LOD(_NoiseTex,sampler_NoiseTex,noiseUV,0).r;
  
                    float noiseStretch = noise * _Stretch + _Offset;
                    float3 colorizedNoise = lerp(_Color.rgb,_Color2.rgb,saturate(noiseStretch));
  
                    //垂直渐变
                    float verticalFade = saturate(sliceOS.y + _HeightOffset) * _Vertical;
                    float verticalNoiseFade = 1 - (verticalFade - noise);
  
                    if(verticalNoiseFade < 0.0001) continue;

                     //将原本在-0.5 ~ 0.5区间 转换到 0 -> 1
                    float2 boxPos = 1 - abs(sliceOS.xz) * 2;
                    float2 lerpNoiseBoxcutoff = lerp(boxPos,verticalNoiseFade,_LerpCutoff);
                    float2 boxCutoff = smoothstep(_Cutoff, _Cutoff + _Smoothness, lerpNoiseBoxcutoff);
                    float boxEdges = saturate(boxCutoff.x * boxCutoff.y);
  
                    float density = _Density * boxEdges * noise;
                    //exp 以e为底的指数函数,指数为负数时候e^x取值范围就是0-1之间
                    float passthrough = exp(-density * stepSize);
                    float3 sliceClouds = colorizedNoise * visibility * (1.0 - passthrough);
  
                    visibility *= passthrough;
  
                    clouds += sliceClouds;
                }
  
                float alpha = saturate(1.0 - visibility);
                float3 coloredDensity = saturate(clouds) * alpha;
                return half4(coloredDensity,alpha);
            }
  
            ENDHLSL
        }
    }
}
```


![[霧効果の学習/video/BaseFog.mp4]]