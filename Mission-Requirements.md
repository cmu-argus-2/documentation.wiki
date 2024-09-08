# Level 1

1. The spacecraft shall conform to the latest version of the CubeSat Design Specification
2. The spacecraft shall be compatible with the ExoLaunch EXOpod Nova deployment system
3. The spacecraft shall be compatible with the environments specified in the latest SpaceX Rideshare Payload User's Guide.
4. The spacecraft shall be capable of operating in a sun-synchronous orbit typical of SpaceX Transporter launches.
5. The spacecraft shall detumble to a residual angular velocity less than 3 deg/sec.
6. The spacecraft shall demonstrate orbit determination with absolute position errors less than 50 km.
7. The spacecraft shall downlink at least 10 images of the Earth in at least VGA (640x480) resolution.


# Level 2

## Mechanical

### Structure

1. Dimensions (1.5 U): 15cm x 15cm x 15cm
Maximum Mass: 3kg (subject to change based on dispenser/LP)

> Measurement in CAD + measurement after production. Mass properties measured in CAD + device measured on weighing scale (CubeSat official procedure). Measure using calipers



2. No components on the sides of the CubeSat can protrude further than 6.5 mm normal to the surface (subject to change based on the dispenser)

> Measure using calipers (see CIFP)

3. Material Specifications: Cube structure must be made from aluminum alloy. (Main structure and rails typically Aluminum 7075, 6061, 6082, 5005, 5052)
External surfaces that contact dispenser rails should be hard anodized

> Material certifications
> Anodized surfaces are tested using digital multimeter

4. Rails: 
Rails have minimum width of 8.5mm
> Measured using calipers (see CIFP)
Surface roughness <1.6 µm, 
> Typically met through Type III hard anodization
Edges of rails should be rounded to a radius of >1 mm, 
> Met through engineering drawings & manufacturer certifications
- Ends of rails on the +/- Z face should have minimum surface area of 6.5 mm x 6.5 mm contact with neighboring rails
- At least 75% of the rail should be in contact with the dispenser rails. 25% of the rails may be recessed. 
> Measurement for this done in CAD

5. Center of Gravity: CubeSat center of gravity should fall within ranges specified in Table 2 of CubeSat requirements. 
> Measurement in CAD + measurement after production. CG/inertia testing at a metrology lab.

6. Testing 
> Vibe Testing : Levels and duration defined by LP
> TVAC Bakeout testing : Test specification determined by LP
> Shock Testing : Test Specification determined by LP 

7. Cubesats sharing a dispenser need a separating mechanism (separation spring guidelines detailed in 2.2.14 of CubeSat requirements)
> Separation springs should have max force <6.7 N and stroke length >2.5mm
> Spring requirements based on manufacturer
> Tests/specific requirements dependent on dispenser

8. Compatible with the ExoLaunch EXOpod Nova deployment system (Dispenser)
> Type: Rail
> Max volume: 12U
> Traits: Access ports, additional mass, extended protrusions, X-Y constraint, Z constraint, -Z Additional Volume (“Tuna Can”).
--

--

</div></b><!--EndFragment-->
</body>
</html>

- <html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-85ba63b8-7fff-27e9-c1d8-94a4fe9858c2"><div dir="ltr" style="margin-left:0pt;" align="left">
Ends of rails on the +/- Z face should have minimum surface area of 6.5 mm x 6.5 mm contact with neighboring rails
--


### Thermal

1. Survive in a high-vacuum environment with a high temperatures

> Test/Verification: Thermal Vacuum Bakeout Testing. Needs to show that the CubeSat was subjected to thermal and vacuum levels in accordance with the CubeSat-to-dispenser ICD requirements

2.  Thermal range for spacecraft

> Survival thermal range: -55℃-105℃

> Acceptance thermal range: -40℃-75℃

3. Heating dissipation

> Typical conduction contact area 7.97 cm²

4. Make sure CubeSat can handle the vacuum and temperature range without being damaged

> Test/verification: TVAC cycling testing (optional) 

--

## Embedded

### Power

1. The CubeSat shall source more power than consumed by the system as a whole.

2. The CubeSat shall contain solar panels that can safely charge the CubeSat’s battery.

3. The CubeSat shall maintain the battery in safe voltage windows.

4. The CubeSat shall maintain the battery in safe temperature windows.

5. The CubeSat shall have the minimum sized battery to power all operational modes.

6. The CubeSat shall generate all necessary voltage rails for powering features.

7. The CubeSat shall enable and disable individual power consuming elements of the CubeSat.

8. The CubeSat shall monitor the power consumption of each individual power consuming element.

9. The CubeSat shall have necessary over-current protection devices.

10. The CubeSat shall monitor power consumption within an acceptable tolerance.

11. The CubeSat shall regulate power consumption within an acceptable tolerance.

### Software

1. The CubeSat software shall employ redundant software practices.

2. The CubeSat shall have fault-tolerance software with autonomous error detection and recovery mechanisms.

4. The CubeSat shall implement a software watchdog.

5. The CubeSat shall control the camera systems. 

6. The CubeSat shall be able to interface with all required avionics

### Hardware

1. All components within the CubeSat shall remain securely fixed in place during launch, ejection, and operation.

2. The CubeSat shall have backup hardware that can work individually away from the main hardware.

3. The CubeSat shall be able to operate within all specified temperature ranges.

4. The CubeSat shall implement a hardware watchdog.

5. The CubeSat shall implement all required avionics 


## Comms/Ops

### Communication
1. Operators shall obtain and provide documentation of proper licenses for use of radio frequencies per CDS 2.4.1.
> Test/verification: confirm operators have the proper licenses

2. Ground station costs less than $XX.
> Test/verification: N/A

3. Ground station is adjustable & precise. 
> Test/verification: 

4. Ground station is easy to set up and debug. 
>Test/verification: 

5. Ground station can transmit/receive XX amount of data to satellite. 
>Test/verification: 

6. Ground station can receive at least 10 images in VGA resolution from satellite. 
>Test/verification:

7. LoRa radio transceiver capable of operating within the amateur radio frequency bands for CubeSats (UHF/VHF).
> Test/verification: confirm LoRa transceiver can operate within the UHF/VHF frequency range.

8. The communications subsystem shall achieve a minimum link margin of 3 dB between the cubesat and the ground station, accounting for free-space path loss, atmospheric losses, antenna gain, and power availability.
> Test/verification: Confirm with calculated link budget

### Operations
1. Designing and creating a ground station interface 
- Include data visualization dashboard, Orbital trajectory displays, spacecraft attitude visualization with frames
- Real-time updates
> Test/verification: confirm that satellite communicates with the dashboard, ensure dashboard/interface is intuitive 

## GNC

## Vision

</div></b><!--EndFragment-->
