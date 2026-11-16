# Voltex Pico - Sound Voltex 风格的迷你控制器
[点击这里查看英文版本](README.md)

<img src="doc/main.jpg" width="80%">

特性：
* 超薄设计，但尽量复刻街机控制器的手感。
* 支持霍尔效应（磁性）开关和普通机械开关。
* 采用我的最新设计：大型按键的平衡机制。
* 霍尔效应旋钮。
* 全面支持 HID 灯光。
* 命令行配置。
* 提供两种尺寸版本：Voltex Jumbo 为街机尺寸，Voltex Pico 大约为其 85%。
* 所有源文件开放。

感谢许多令人尊敬的爱好者和公司将他们的工具或材料免费或开源（KiCad，OnShape，InkScape，Raspberry 相关工具, 嘉立创，等）。

特别感谢社区项目和开发者的帮助，还有如下项目：
* RP_Silicon_KiCad: https://github.com/HeadBoffin/RP_Silicon_KiCad
* Type-C: https://github.com/ai03-2725/Type-C.pretty
* USBemani: https://github.com/progmem/usbemani (Spoof 模式的 USB 描述符)

## 其他项目
你也可以查看我其他的酷炫项目。

<img src="https://github.com/whowechina/popn_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/iidx_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/chu_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/mai_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/diva_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/aic_pico/raw/main/doc/main.gif" height="100px"> <img src="https://github.com/whowechina/groove_pico/raw/main/doc/main.gif" height="100px">  <img src="https://github.com/whowechina/geki_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/musec_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/ju_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/bishi_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/nos_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/voltex_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/chord_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/dance_pico/raw/main/doc/main.jpg" height="100px">
<img src="https://github.com/whowechina/arcade_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/rock_pico/raw/main/doc/main.jpg" height="100px">

* Popn Pico: https://github.com/whowechina/popn_pico
* IIDX Pico: https://github.com/whowechina/iidx_pico
* Chu Pico: https://github.com/whowechina/chu_pico
* Mai Pico: https://github.com/whowechina/mai_pico
* Diva Pico: https://github.com/whowechina/diva_pico
* AIC Pico: https://github.com/whowechina/aic_pico
* Groove Pico: https://github.com/whowechina/groove_pico
* Geki Pico: https://github.com/whowechina/geki_pico
* Musec Pico: https://github.com/whowechina/musec_pico
* Ju Pico: https://github.com/whowechina/ju_pico
* Bishi Pico: https://github.com/whowechina/bishi_pico
* Nos Pico: https://github.com/whowechina/nos_pico
* Voltex Pico: https://github.com/whowechina/voltex_pico
* Chord Pico: https://github.com/whowechina/chord_pico
* Dance Pico: https://github.com/whowechina/dance_pico
* Arcade Pico: https://github.com/whowechina/arcade_pico
* Rock Pico: https://github.com/whowechina/rock_pico

## **声明** ##
我在个人时间内制作了这个项目，没有任何经济利益或赞助。我将继续改进这个项目。我已尽我所能确保所有内容的准确性和功能性，但总有可能出现错误。如果你因使用这个开源项目而造成时间或金钱的损失，我不能负责。感谢你的理解。

## 关于许可证
它是 CC-NC 授权。所以你只能给自己和你的朋友 DIY，不能利用这个项目赚钱，比如收费的代做，出售整机等，连源作者都不敢提的抄袭或者稍微改改换个名字来打擦边球就更不可以了。注意团购和拼单订购原始元器件是合理的，非盈利的方式卖掉剩余的元器件也是可以接受的。

如果希望找我购买成品或者寻求商用授权，请联系我（Discord，QQ 群，闲鱼，微信群或者在 issue 区留下你的联系方式）。

## 我的 Discord 服务器邀请
https://discord.gg/M8f2PPQFEA

## 如何制作
### PCB 和组件
* 前往 JLCPCB 使用 gerber zip 文件下单（最新的 `Production\PCB\voltex_xxx_vvv.zip`），常规 FR-4 板材，黑色或白色，**1.6mm** 厚度。制作 Voltex Jumbo 需要 2 块 PCB。
* 1x 树莓派 Pico 或引脚兼容的克隆板 (U1)。  
  https://www.raspberrypi.com/products/raspberry-pi-pico
* 1x USB Type-C 插座 (918-418K2023S40001 或 KH-TYPE-C-16P)
* 50x 0603 0.1uF 电容（PCB 上所有电容，大部分是可选的）。
* 4x 0603 5.1kohm 电阻 (R1, R2, R3, R4)。
* 2x ALPS SKHHBVA010 或兼容的（6\*6\*7mm）轻触开关，用于 AUX 按钮。
* 22x 反向贴装 WS2812B-3528 RGB LED（PCB 上所有对应焊盘）。
* 18x WS2812B-4020 侧发光 RGB LED (DL1-DL9, DR1-DR9)。
* 2x TMAG-5273A1 或 TMAG5273A2，SOT23-6 封装 (U3, U4)。

* **以下仅适用于 Voltex Pico：**
  * 12x U 形 2U 卫星轴钢丝，也可以从普通 2U MX 卫星轴里拆。
  * 1x 凯华 Choc 矮轴，用于 START 按钮 (B7)，及一个配套的无字半透明键帽。
  * 4x 1.0mm 间距 6P FPC 连接器，下接触，前翻盖。
  * 2x 1.0mm 间距 6P FPC 排线，长度 25mm 到 30mm；更长一些也可以，只要适当折弯即可。

* **以下仅适用于 Voltex Jumbo：**
  * 4x U 形 2U 卫星轴钢丝，也可以从普通 2U MX 卫星轴里拆。
  * 8x U 形 3U 卫星轴钢丝，可能比较难找，也可以用 2U 替代（注意使用对应的 3D 打印部件）。
  * 8x SH1.0 4P 卧式贴片连接器。
  * 2x 凯华 Choc 矮轴，用于 START 按钮 (B4)，及配套的无字半透明键帽。
  * 4x SH1.0 4P 硅胶排线，直通连接（也称反向排列），长度 10cm。

* **以下仅适用于常规机械轴版本。**
  * 6x 凯华 Choc 矮轴。4 个 BT 按钮选择重力轴（70gf+），2 个 FX 按钮选择常规力度的轴（50gf）。

* **以下仅适用于霍尔效应（磁轴）版本。**
  * 1x ADG708BRUZ，8 选 1 模拟开关，TSSOP-16 封装 (U2)。
  * 1x LM4040 并联电压基准，请选用 2.0V、2.1V 或 2.5V 基准电压的型号，SOT23-3 封装 (U6)。
  * 1x LP5907MFX-4.5 或 TPS7A2042PDBVR LDO（低压差稳压器），SOT23-5 封装 (U7)。
  * 6x SS49E 或兼容的线性霍尔效应传感器，SOT23-3 封装。
  * 1x 1kohm 电阻，0603 封装 (R5)。
  * 1x 50kohm 电阻，0603 封装 (R6)。
  * 1x 3.3V 稳压二极管（齐纳管），SOD-123 或 SOD-123F 封装，如 BZT52H-C3V3 (Z1)。
  * 6x 矮磁轴。
  * 4x 矮轴用的重弹簧（60gF+），用来替换 4 个 BT 主按钮的磁轴的原装弹簧。可以单独购买或从凯华 Choc 重力矮轴里拆。
  * Voltex Jumbo 需要根据版本，在左侧 PCB 上焊接 "HALL" 或 "BT" SH1.0 连接器。

* 以下图片展示焊接好的 Voltex Pico PCB（较新版本的 PCB 可能有变化），是磁轴版本。
  <img src="doc/pcb1.jpg" width="90%">  
  <img src="doc/pcb2.jpg" width="90%">

* **Voltex Jumbo 的重要说明：**左侧只焊接没有 "R" 标记的元件，或仅在封装没有 "R" 标记的一侧焊接元件；右侧只焊接带有 "R" 标记的元件，或仅在封装上带有 "R" 标记的一侧焊接元件。

* 以下图片展示一组焊接好的 Voltex Jumbo PCB（较新版本的 PCB 可能有变化），是磁轴版本。图片顺序为左上、右上、左下、右下。
  <img src="doc/pcb_left1.jpg" width="45%">
  <img src="doc/pcb_right1.jpg" width="45%">
  <img src="doc/pcb_right2.jpg" width="45%">
  <img src="doc/pcb_left2.jpg" width="45%">

### 重要焊接提示
* 注意 2 个过孔。忘记焊接或在过程中留下气泡是常见的疏忽。为避免这种情况，从孔的一侧慢慢焊接，使用最少的焊丝和大量助焊剂。
* 反向贴装 LED 焊接在 PCB 的底面。
* Voltex Pico 的 D4 实际上需要常规 WS2812B-3528 RGB LED，而不是反向贴装的。可以用反向贴装 LED 改造：将 4 个引脚弯到底部即可变成常规 WS2812B-3528。
  <img src="doc/3528bend.jpg" width="30%">
* 注意 WS2812B-4020 的方向。DL1 到 DL4 和 DR1 到 DR4 是侧面发光，而 DL5 到 DL9 和 DR5 到 DR9 是顶部发光。
* 您不需要焊接所有电容，只焊接 IC 旁边的那些就可以了。
* Z1 用于保护 Pico 免受过高电压影响，不要忽视它。
* 有很多 LDO 和并联基准电压型号，只要它们具有相同的封装、引脚和电压，您就可以使用它们。最佳 LDO 电压为 4.0 到 4.5V，不应超过 4.5V，因为负载下的 USB 电压可能会更低。并联基准电压应为 2.0 到 2.5V，大约是 LDO 电压的一半。
* 普通机械轴需要把轴体焊接到 PCB 上，但是磁轴不需要，磁轴只需要关注磁铁对准 PCB 上面的小白圆圈。

### 测试 PCB
* 现在可以测试 PCB，先烧录固件进去。
* 侧面 LED 和旋钮 LED 应以彩虹模式点亮。
* 按钮 LED 会响应按钮按压（磁轴需要临时把轴体上去并校准）。
* Voltex Pico 应被识别为 USB HID 设备，这里是测试页面。  
  https://whowechina.github.io/iidx_pico/Tools/gamepad_test.html
* 将磁性螺丝刀尖端靠近 TMAG5273 传感器，您会注意到测试页面中相应的轴会移动。两个传感器都测试一下。

### Voltex Pico：传感器 PCB 分离和焊接
* 如果一切正常，您可以从主板上切断（甚至直接掰下来）2 个小传感器板。
* 用 FPC 排线连接传感器 PCB 和主 PCB。老版本的 PCB 没有 FPC 连接器，所以要焊接细软的电线来连接。  
  <img src="doc/sensor_pcb.jpg" width="80%">

### Voltex Jumbo：连接左右侧 PCB
* 按照 PCB 上的标记，使用 SH1.0 4P 硅胶排线连接左右侧 PCB。
* 右侧的 "HALL_BT" 连接到左侧 PCB 上的 "HALL" 或 "BT"，具体取决于所制作的版本。
* 排线应穿过后文所述的铰链硅胶管。

### 3D 打印
#### 通用说明
* PLA 或 PETG。
* 层高：0.2mm
* 支撑：否，除非另有说明。
* 文件始终使用毫米单位，而非英寸。
* 以下打印部件的说明围绕 Voltex Pico 展开，Voltex Jumbo 比较相似，就不再单独说明。
* 文件名以 "Voltex Pico" 开头的适用于 Voltex Pico，以 "Voltex Jumbo" 开头的适用于 Voltex Jumbo。

* Voltex Pico 的 `_Insert` 文件适用于使用热熔螺母的版本。Voltex Jumbo 只有热熔螺母版本。
* Voltex Jumbo 的主 BT 按钮平衡结构可选 2U 或 3U，因此有带 `_2U` 或 `_3U` 的文件名。强烈推荐 3U，手感会好很多。

#### 2x 旋钮部件
* 旋钮：`Production\3DPrint\* - Knob.stl`，透明，半透明。倒置打印。
* 轴承固定器：`Production\3DPrint\* - Bearing Fixer.stl`。
* 磁铁座：`Production\3DPrint\* - Magnet Seat.stl`。

#### 按钮部件
对于常规机械轴版本，根据您的轴体类型选择 Choc V1 或 Choc v2 键帽。对于磁轴版本，始终选择 Choc V2。
**所有按钮键帽都倒置打印。**
注意如果您的轴体比通常的稍高，主按钮和 FX 按钮需要使用 `*_TallFix.stl` 文件。

* 主 BT：`Production\3DPrint\* - BT Choc V?.stl`，白色。
* FX BT：`Production\3DPrint\* - FX-? Choc V?.stl`，烟雾透明。需要支撑。

#### 侧翼部件
* 侧翼底座：`Production\3DPrint\* - * Wing Base.stl`，黑色。
* 侧翼盖：`Production\3DPrint\* - * Wing Cover.stl`，左侧青色，右侧橙色。倒置打印。

#### 外壳部件
* 底座：`Production\3DPrint\* - Base.stl`，黑色。
* 支撑：`Production\3DPrint\* - Support.stl`，透明，半透明。
* 面板：`Production\3DPrint\* - Panel Combo.3mf`，白色或接近白色，如果有多色系统，logo 和图案用黑色。倒置打印。

### 大按钮的超薄平衡机制
在组装之前，我要这种适用于大按钮的超薄平衡机制。我设计它的初衷是让超薄的 Voltex Pico 成为可能。

平衡的意思是按钮在按下时不会摇摆。摇摆的按钮就像跷跷板，按钮的几个角落不能同步上下移动，这使得按钮手感不好且不可靠。

街机来说平衡从来都不是问题，因为街机框有足够的垂直空间。它们可以使用"导管"的按钮平衡机制。只要管子足够长（相对于管子和轴之间的间隙），按钮只会在水平方向上轻微移动或旋转，但绝不会像跷跷板一样摇摆。

从技术上讲，对于只有几毫米垂直空间的超薄控制器，我们仍然可以使用导管平衡技术，但如此小的管子和轴会很难制作或买到，更不用说滑动表面材料了。简单说就是对 DIY 而言是行不通的。所以我们必须使用基于杠杆的平衡机制，就像现代键盘那样。

键盘的长键帽只是"一维"的，它只需要在其 X 轴上有一个平衡轴（卫星轴）。但大型的街机按钮，它们一般是圆的或者方，它们需要"二维"平衡。所以有些爱好者用 2 个平衡轴，彼此垂直放置。从技术上讲这会起作用，但有些问题。
  * 轴芯和卫星轴的垂直空间占用对于超薄控制器来说不理想。
  * 需要精确的键帽轴芯孔（连接轴体和卫星轴），微小的错位可能会造成应力并带来过大的摩擦阻尼。
  * FDM 和 SLA 3D 打印都有自己的公差，很容易造成错位。

所以在这里我介绍我的方式。
首先，我仍然使用基于杠杆的平衡，就像键盘中的那样。传统键盘卫星轴里有一个 U 型的钢丝，它安装到两个外壳单元中（我们称之为"卫星轴座"）。它围绕其轴侧旋转并驱动两个连接器（轴芯）同时上下移动。

我的方案是，移除外壳单元和轴芯，让 U 型钢丝直接驱动键帽。移除轴芯后，键帽和杠杆的耦合对错位更加宽容；移除外壳单元后，垂直空间占用更小，对超薄控制器来说非常理想的。

给钢丝用的"轴承"是直接随着底部外壳打印。键帽则有小孔供杠杆臂穿过。FDM 3D 打印机可以轻松打印它们。

  <img src="doc/big_thin_button_stab.webp" width="80%">

Voltex Pico 的大 BT 按钮以及 FX 按钮都用了这种新的平衡机制。

### 组装
#### 需要的其他组件
* 6x **M2.5\*(14mm-16mm) 螺丝** 用于将磁铁座固定到旋钮。
* 8x **M2\*6mm 螺丝** 用于固定轴承（轴承固定器到侧翼盖）。
* 2x 6702zz (15x21x4mm) 轴承用于旋钮。
* 2x 圆形磁铁，直径 5mm、高 2mm，必须是径向/直径磁化（N-S 极在弯曲侧）。
* 一些薄胶带（如醋酸胶带或高温特氟龙胶带）将磁铁固定到位。
* 一些 10mm 直径硅胶防滑垫用于底部。
* 一些 1mm 厚的软毛毡布用于阻尼旋钮。

##### 仅适用于 Voltex Pico
* 6x **M2\*8mm 螺丝** 用于将侧翼底座固定到侧翼盖；如果使用热熔螺母，则使用 **M2\*6mm**。
* 12x **M3\*(4mm-5mm) 螺丝** 用于将 PCB 固定到底座部件。
* 10x **M3\*8mm 螺丝** 用于固定底座、侧翼底座、支撑和面板；如果使用热熔螺母，则使用 **M3\*6mm**。
* 6x **M2\*3mm\*3mm 热熔螺母**，用于侧翼（仅热熔螺母版本）。
* 12x **M3\*4mm\*4mm 热熔螺母**，其中 10 个用于面板，2 个用于侧翼（仅热熔螺母版本）。

#### 仅适用于 Voltex Jumbo
* 22x **M2.5\*4mm\*3.5mm 热熔螺母（长度\*外径）**，用于底座。
* 10x **M2\*3mm\*3mm 热熔螺母**，用于侧翼。
* 14x **M2.5\*(10-11mm) 平头（沉头）螺丝**，用于将面板固定到底座。
* 8x **M2.5\*6mm 螺丝**，用于将支撑固定到底座。
* 10x **M2\*8mm 螺丝**，从底部拧入以固定侧翼。
* 2 根硅胶管，内径 **25mm**、外径 **27mm**，裁成 **53mm** 长，用作铰链。

#### Voltex Pico 组装步骤
1. 我们从轴承开始，把轴承装到侧翼盖，使用轴承固定固定器和 M2\*6mm 螺丝把它们固定。  
   <img src="doc/assemble_bearings.jpg" width="60%">

2. 从软毛毡布上剪一个环，用来给旋钮提供阻尼。如果您觉得这太困难，可以在旋钮和传感器 PCB 之间放几层毛毡层，也有效。   
   <img src="doc/felt_damping.jpg" width="60%">

3. 用磁铁座和 M2.5 螺丝将旋钮固定到轴承（长螺丝是为了加固旋钮轴）。然后将磁铁放入中心座。如果您有一些薄胶带，贴上面封住，这样磁铁就不会掉出来。  
   <img src="doc/assemble_knob.jpg" width="45%"> <img src="doc/magnet_seal.jpg" width="45%">

4. 将主 PCB 放入底座部件，将传感器 PCB 放入侧翼底座部件。使用 M3\*(4mm-5mm) 螺丝将 PCB 固定到底座部件。  
   <img src="doc/assemble_PCB.jpg" width="30%"> <img src="doc/assemble_PCB2.jpg" width="50%">

5. 是时候安装键帽和平衡结构了。很简单，直接看图片吧。您可以应用一些薄的泡棉垫来阻尼键帽噪音，但这不是必需的。润滑一下钢丝会让运动更平滑。对于磁轴版本，磁轴可以用硅橡胶粘到 PCB 上，但不粘也是完全可以的。  
   <img src="doc/assemble_keycap.jpg" width="40%"> <img src="doc/assemble_keycap2.jpg" width="40%"> <img src="doc/assemble_keycap3.jpg" width="80%">

6. 装上支撑和面板。使用 M3\*(8mm-10mm) 螺丝固定底座，侧翼上的两颗先空着。

7. 装上侧翼盖（上面已经装了旋钮），使用 M2\*(8mm-10mm) 螺丝将它们固定（参见图片中的 M2 螺丝）。并在剩余的螺丝孔上使用 M3\*(8mm-10mm) 螺丝（每边一个）。贴上硅胶垫，它们不是很好看但可以防止控制器在桌上滑动。   
   <img src="doc/assemble_wing_m2.jpg" width="25%"> <img src="doc/assemble_pads.jpg" width="70%">
   
8. 恭喜！您已经完成了组装。  
   <img src="doc/assemble_done.jpg" width="80%">

### Voltex Jumbo 说明
* 左右两侧都需要组装。
* 侧翼底部的螺丝孔有一层薄膜封住（它用于提升螺丝孔的打印质量），用尖锐物戳穿即可。
* 需要为铰链打孔。可以打印 `Voltex Jumbo - Hinge Hole Helper.stl` 部件来辅助定位，确保孔位准确。
* 连接左右两侧的排线应穿过铰链管，并妥善整理两端多余的线长。
* 安装支撑部件之前，先将铰链管钩到两侧的柱子上。

#### 注意事项
* 每台 3D 打印机和耗材都有自己的公差。如果您发现键帽上的孔太紧，使用针或刀将其稍微扩大一点。
* 螺丝很容易破坏 3D 打印部件。所以不要拧得太紧。当您注意到阻力突然增加时，停止拧螺丝。

### 固件
* UF2 文件在 `Production\Firmware` 文件夹中。
* 第一次烧写固件，请在连接 USB 到 PC 时按住 BOOTSEL 按钮，会出现一个名为"RPI-RP2"的磁盘。将 UF2 固件二进制文件拖入其中就好了。底面有一个小孔，它正对着 BOOTSEL 按钮。
* 如果它已经在运行 Voltex Pico 固件，您可以在命令行中使用"update"或在连接 USB 时按住至少 4 个按钮进入更新模式。
* 要访问命令行，您可以使用此 Web 串行终端连接到控制器的 USB 串行端口。（注意："?" 用于帮助）  
  https://whowechina.github.io/iidx_pico/Tools/cli_tool.html

### 使用方法
* 如果您构建了霍尔效应开关版本，您需要先校准（`calibrate` 命令）。您可以在命令行中设置触发和复位点。
* 只需插入并开始游戏。
* 您可以通过 `knob rate` 命令设置旋钮分辨率。
* 您可以通过 `trigger` 命令设置触发和复位点（仅限霍尔效应开关版本）。
* 双 START 默认按 OR 组合；使用 `start <or|and>` 可切换为 OR 或 AND 组合。
* 按住左辅助按钮插入以进入 Konami 模拟模式；右侧用于常规模式。

## CAD 源文件
我使用的是 OnShape 的免费订阅，它很强大，但不能将原始设计存档到本地，所以我只能在这里分享链接。模型文件都是从这个在线文档导出的。  
  https://cad.onshape.com/documents/757c9485a30088ef0335481e/w/af98e079c47cba7d81086e65/e/9703cb81cc6ed9c6ec563897
