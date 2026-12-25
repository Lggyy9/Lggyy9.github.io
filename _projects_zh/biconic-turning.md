---
layout: page
title: "大口径光学元件的补偿式单点金刚石车削"
description: "根据实测面形误差修正刀具路径，用于大口径凹球面铜镜和双锥面镜的超精密车削。"
img: assets/img/projects/large-aperture-optics-cover.png
importance: 2
_styles: >
  #copper-mirror, #biconic-mirrors { scroll-margin-top: 5rem; }
  .mirror-plots { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 1rem; text-align: center; font-size: .95rem; }
  .mirror-plots figure { margin: 0; }
  .mirror-plots img[data-zoomable] { background: white; }
  .mirror-modes { grid-template-columns: repeat(5, minmax(0, 1fr)); gap: .75rem; }
  .mirror-scale { display: flex; align-items: center; justify-content: center; gap: .35rem; white-space: nowrap; font-size: .8rem; }
  .mirror-scale img { width: 45%; min-width: 0; max-width: 14rem; height: .5rem; }
  @media (max-width: 740px) {
    .mirror-modes { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .mirror-modes > :first-child { grid-column: 1 / -1; width: 50%; justify-self: center; }
  }
  @media (max-width: 560px) { .mirror-results { grid-template-columns: 1fr; } }
---

<div class="row">
    <div class="col-12">
        {% include figure.liquid loading="eager" path="assets/img/projects/large-aperture-optics-cover.png" alt="超精密金刚石车床（左）与LuphoScan光学轮廓仪（右）" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>

[凹球面铜镜](#copper-mirror) · [双锥面镜](#biconic-mirrors)

<h2 id="copper-mirror">大曲率半径凹球面铜镜</h2>

**面向产业的工程项目** | 2026年12月 | 角色：主要完成人

**关键词：** 慢刀伺服单点金刚石车削 · 面形误差分解 · 刀次间重复性 · Z 轴伺服跟随

- 针对 220 mm × 180 mm 凹球面铜镜的整体曲率和面形精度要求，开发了基于 LuphoScan 420 HD 实测面形的补偿算法。
- 设计了一组拟合基函数，将去除最佳拟合球面后的残差分解为径向分量和前三阶周向谐波。通过比较不同刀次的径向轮廓以及各阶谐波的幅值和相位，评估各误差分量的重复性，并据此确定各分量的补偿比例。
- 利用基函数沿径向无限阶可导的特性，构造了在镜面中心平滑过渡、无尖点的预补偿面，便于 Z 轴伺服系统平稳跟随补偿轨迹。
- 为 250UPL 超精密车床计算补偿刀具路径，生成慢刀伺服（STS）数控程序。补偿后，RMSi 最低降至 **23 nm**（限值 50 nm），较补偿前的 89 nm 降低了 **74.2%**。对同一加工面两次测得的凹向 PWR 分别为 1401 nm 和 1384 nm，均在 900～1500 nm 的规定范围内。

<div class="mirror-plots mirror-modes">
    <div>
        <strong>实测去球残差</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-residual.png" alt="实测面形去除最佳拟合球面后的残差" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−320</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+320 nm</span></div>
    </div>
    <div>
        <strong>径向分量</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-radial.png" alt="呈同心环状分布的径向误差" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−180</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+180 nm</span></div>
    </div>
    <div>
        <strong>一阶周向分量</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-harmonic-1.png" alt="每转起伏一次的一阶周向误差" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−120</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+120 nm</span></div>
    </div>
    <div>
        <strong>二阶周向分量</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-harmonic-2.png" alt="呈鞍形分布的二阶周向误差" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−120</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+120 nm</span></div>
    </div>
    <div>
        <strong>三阶周向分量</strong>
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-harmonic-3.png" alt="每转起伏三次的三阶周向误差" class="img-fluid rounded" zoomable=true %}
        <div class="mirror-scale"><span>−40</span><img src="{{ '/assets/img/projects/copper-mirror-component-scale.png' | relative_url }}" alt=""><span>+40 nm</span></div>
    </div>
</div>
<div class="caption">
    实测面形误差分解为径向分量和前三阶周向谐波。各图色标范围不同。
</div>

<div class="mirror-plots mirror-results">
    <div>
        <strong>补偿前</strong> · RMSi 89 nm
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-before.png" alt="补偿前的面形误差，中心偏低，外圈沿周向起伏明显" class="img-fluid rounded" zoomable=true %}
    </div>
    <div>
        <strong>补偿后</strong> · RMSi 23 nm
        {% include figure.liquid loading="lazy" path="assets/img/projects/copper-mirror-after.png" alt="补偿后的面形误差，镜面各处的起伏减小" class="img-fluid rounded" zoomable=true %}
    </div>
</div>
<div class="mirror-scale"><span>−320</span><img src="{{ '/assets/img/projects/copper-mirror-error-scale.png' | relative_url }}" alt=""><span>+320 nm</span></div>
<div class="caption">
    慢刀伺服补偿前后的实测去球残差，两图采用相同色标。
</div>

---

<h2 id="biconic-mirrors">大口径双锥面镜</h2>

**面向产业的工程项目** | 2026年4月 – 2026年7月 | 角色：主要完成人

**关键词：** 慢刀伺服单点金刚石车削 · LUPHOScan光学轮廓仪 · 双方向曲率误差小于1% · RMSi小于30 nm

- 主导了双锥面光学元件生产加工中系统性面形误差的诊断，并制定了相应的补偿策略。
- 针对不同误差形态，开发了特征化的面形误差拟合算法，以较低的拟合残差准确表达实测面形误差。
- 为不同设计参数的双锥面生成补偿后的刀具路径，并支持其在超精密金刚石车削生产中的实施。
- 开发了误差源识别、面形误差拟合和补偿刀具路径生成的核心动态链接库，并集成到面向生产的软件系统中，交付实验室工程师日常使用。

<div class="row">
    <div class="col-12 col-md-6 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-before.jpg" alt="补偿前：加工后双锥面的LuphoScan测量结果（偏差图、三维视图、轮廓与面形误差统计）" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
    <div class="col-12 col-md-6 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-after.jpg" alt="补偿后：同一双锥面的LuphoScan测量结果" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    某双锥面补偿加工前（左）、后（右）的LuphoScan面形测量结果：偏差图、X/Y方向轮廓和面形误差统计。
</div>
<div class="row">
    <div class="col-12 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-software-pathplan.png" alt="CAM软件截图：刀具路径规划窗口" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    CAM软件中的刀具路径规划：双锥面工件与工艺参数、带螺旋刀具路径的曲面模型，以及规划的X/Z轴运动和刀刃接触角。
</div>
<div class="row">
    <div class="col-12 mt-3">
        {% include figure.liquid loading="eager" path="assets/img/projects/biconic-turning-software-compensation.png" alt="CAM软件截图：路径补偿窗口" class="img-fluid rounded z-depth-1" zoomable=true %}
    </div>
</div>
<div class="caption">
    同一软件中的路径补偿：导入测量数据、计算面形误差、用正弦谐波叠加拟合并导出补偿后的刀具路径；各面板依次为误差图、拟合点云和拟合残差。
</div>
