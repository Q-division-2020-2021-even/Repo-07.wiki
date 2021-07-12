# Motor Sizing:
###  1. Weight of the musical bot=3kg.
###  2. Number of DC motors required is=2.
###  3. Weight cutting on each motor=3/2=1.5kg.
###  4. Radius=16*10^-3m.
###  5. Coefficient of friction-0.3.
###  6. Acceleration due to gravity(g)=9.8ms^-2.
###  7. F=μmg=4.41.
###  8. Torque(T)=F*R=4.41*0.016+0.07056N-m=0.7056kgcm.
###  9. Total Torque=T*FOS=0.7056*1.5=1.0584kgcm


### Therefore two DC motors of 60rpm are required.

# Battery Sizing:
**DC motor-2-12V-600mA**

**LED-2-10V-40mA**

**Arduino-1-5V-100mA**

**For 12V the total current required is 600mA i.e. 0.6A**
**For 5V adaptor total current required is 140mA i.e. 0.14A**

**Assuming FOS as 1.2 so,**
**For 12V adaptor the total current required = 600*1.2 = 720mA**
**For 5V adaptor the total current required =140*1.2 = 168mA**

**Therefore, we need 2 adaptors of 12V and 3 adaptor of 5V each of 1A current ratings.**


