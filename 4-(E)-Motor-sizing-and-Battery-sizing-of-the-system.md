## Motor sizing and battery sizing
# Motor sizing
1.For servo motor
Wkt, Force=mass*gravity
mass=200g
g=9.8
u=0.45
F=0.2*9.8
F=1.96N

Torque=FD/2 or F*r
T=1.96*2
 =3.92N

2.For DC motor
 F=mg
  =1*9.8
  =9.8N
since we used 2 DC motor so F=19.6kg

Torque=FD/2 or Fr
T=1.96*2
 =3.92
  Therefore we can use 30 RPM DC motor




# Battery sizing
 1.Servo motor = T*L*no of motors
                =1*650*1
                =650mA
 Factor of safety=1.2
 Therefore the total current required is =650*1.2=780mA

 2.DC motor=Timex current * No of motors
            =1*300*2
            =600mA
Factor of safety=1.2
Therefore total current required is 600*1.2=720mA