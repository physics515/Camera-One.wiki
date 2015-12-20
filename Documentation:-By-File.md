# Contents

This page contains a file by file description of each file in order by level in the repository. Each file description will represent three files, each with the following extensions, *.SLDPRT/*.SLDASM, these are Solidworks part and assembly files and the files in which all of the parts will be modeled (this is where the work gets done),  *.STL, or the STereoLithography format, this is the type of 3D model that GitHub supports and is used mostly for the purpose of tracking changes within the repository,  *.3mf, 3D Manufacturing Format has been included in order to cover all of the bases (It's baked into Windows and hobbyist are more than welcome to provide feedback on this project and even the most non-technical hobbyist can use the Windows 10 3D builder and give us great feedback if they were to print these files(don't print yet, it's way too early!)).
<br>
---

# /Camera-One/Camera One/
<br>
## Camera One .SLDASM, .STL, .3MF

A Solidworks Assembly file, this file shows the camera modeled in a 100% assembled view. Because there will be thousands of eventual configurations this file will not always be the only assembly file in the repository, but until the project reaches v1.0, meaning an assembly that has met all of the initial design goals and is ready for manufacturing, I feel that it would be helpful if everyone was working from the same assembly.
<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/Body-Plastic-HQ.jpg" width=100%></p>
<br>
---
<br>
# /Camera-One/Camera One/Base/

## Base .SLDPRT, .STL, .3MF

A part file, this is the internal skeleton of the camera, it allows for mounting and communication passage between modules. Communication can come in many forms, such as electrical wiring, pneumatic tubing, mechanical gearing, etc. Please keep this in mind when editing this model.
<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/Chasis-Plastic-HQ.jpg" width=100%></p>
<br>
---
<br>
# /Camera-One/Camera One/Hardware/
<br>
## ./Hardware/ChassisStandoff .SLDPRT, .STL

<b>NROUND6SS</b> - Standoff Round Coupler Stainless from www.belmetric.com<br>
M6, M6x1, M6x1.00 Metric Round Inner Thread Rod Coupling nut

Length: 20mm length
Outer Diameter: 10mm 
A2 Stainless Steel

Also known as round stud connector

<br>
## ./Hardware/LensMountingScrew .SLDPRT, .STL

<b>McMaster Carr Part#:</b> 92552A459<br><br>
<b>Thread</b><br>
<b>Size:</b> M6<br>
<b>Pitch:</b> 1.0 mm<br>
<b>Length:</b> 20 mm<br>
<b>Head Style:</b> Knurled<br>
<b>Head Profile:</b> Low<br><br>
<b>Head</b><br>
<b>Diameter:</b> 24 mm<br>
<b>Height:</b> 5.0 mm<br>
<b>Material:</b> Steel<br>
<b>Finish:</b> Black-Oxide<br>
<b>Drive Style:</b> Unslotted<br>
<b>RoHS:</b> Compliant<br>

<br>
## CaptivePinM4x1 .SLDPRT, .STL, .3MF

A part file, imported from McMaster Carr, a standard captive pin. Diameter M1, overall length 4mm, Pem® Part Number MPP-1MM-4, Additional Specifications Miniature Metric.

<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/Hardware-PackardShutterPin-Stainless-HQ.jpg" width=100%></p>
<br>

## ModuleMountingScrew .SLDPRT, .STL, .3MF

A part file, imported from McMaster Carr, a type 316 stainless steel cup point set screw. Point Style Cup, Material Type 316 Stainless Steel, Thread Size M8, Pitch 1.25 mm, Length 8 mm, Drive Style Hex Socket, Hex Size 4mm, RoHS Compliant, Part # 92029A301.
<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/Hardware-MountingScrew-Stainless-HQ.jpg" width=100%></p>
<br>

---
<br>
# /Camera-One/Camera One/Lens and Shutters/Packard Shutter/

## M42Mount-Packard .SLDASM, .STL, .3MF

A Solidworks Assembly file, this file contains a lens module assembly. This lens module is fitted with a standard M42 lens mounting system with manual focus support only, a simple shutter design based on the 2 leaf Packard design and a pneumatic firing system with Bulb and/or Time mode(s). This module falls in line with v1.0 spec and should be completed before any other lens module design is attempted.

A reference to learn more about this particular design:
[Photographic Shutter US 549681 A](https://www.google.com/patents/US549681?dq=packard+shutter&hl=en&sa=X&ei=mch0Vc6JNciDsAX3iIDwAg&ved=0CB0Q6AEwAA)
<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/LensMount-Packard-HQ.jpg" width=100%></p>
<br>
---
<br>
# /Camera-One/Camera One/Lens and Shutters/Packard Shutter/Components/

## Leaf .SLDPRT, .STL, .3MF

A Solidworks part file, the "leaf" or "blade" of the shutter is the moving part the blocks the light from entering the camera when the shutter is in the closed position.

A reference to learn more about this particular design:
[Photographic Shutter US 549681 A](https://www.google.com/patents/US549681?dq=packard+shutter&hl=en&sa=X&ei=mch0Vc6JNciDsAX3iIDwAg&ved=0CB0Q6AEwAA)

<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/ShutterLeaf-CarbonFiber.jpg" width=100%></p>

## M42Mount-Packard-Part .SLDPRT, .STL, .3MF

A Solidworks part file, the Lens Module mounts to the Base, has a M42 Lens mount and mounting details for Packard Shutter hardware.

A reference to learn more about this particular design:
[Photographic Shutter US 549681 A](https://www.google.com/patents/US549681?dq=packard+shutter&hl=en&sa=X&ei=mch0Vc6JNciDsAX3iIDwAg&ved=0CB0Q6AEwAA)
[M42 Mount - Wikipedia](http://en.wikipedia.org/wiki/M42_lens_mount)
<br>

## ./Hardware/Lens Insert Thumb Screw .SLDPRT, .STL

<b>McMaster Carr Part#:</b> 92552A414<br><br>
<b>Thread</b><br>
<b>Size:</b> M3<br>
<b>Pitch:</b> 0.5 mm<br>
<b>Length:</b> 10 mm<br>
<b>Head Style:</b> Knurled<br>
<b>Head Profile:</b> Low<br><br>
<b>Head</b><br>
<b>Diameter:</b> 12 mm<br>
<b>Height:</b> 2.5 mm<br>
<b>Material:</b> Steel<br>
<b>Finish:</b> Black-Oxide<br>
<b>Drive Style:</b> Unslotted<br>
<b>RoHS:</b> Compliant<br>

<br>
<p align="center"><img src="https://github.com/Creative515/Camera-One/blob/master/Branding/Renders/PackardShutter-ChromePlatedSteel.jpg" width=100%></p>
<br>
---
<br>
# /Camera-One/Camera One/Module/
### /Bottom Module/ : /Left Hand Module/ : /Rear Module/ : /Right Hand Module/ : /Top Module/
Camera One is designed so that the top right-hand corner is twice as round as all other corners this adds not only a beautiful aesthetic but also solves some trivial issues, for instance this allows you to orientate the camera quickly if there are no other signals in sight or currently mounted on the Base, also since only one of the corners are rounded the Top, Bottom, Left-Hand and Right-Hand Modules can only be inserted in there respective places due to size constraints, though they can be oriented different ways within those locations. This also gives a visual que for the orientation of the Rear Module.

## Bottom Module .SLDPRT, .STL, .3MF

A Solidworks part file.