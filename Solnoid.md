Double solenoids are controlled by the DoubleSolenoid class in WPILib. 
These are constructed with two port numbers to pass to the constructor, a forward channel (first) and a reverse channel (second). 
The state of the valve can then be set to kOff (neither output activated), kForward (forward channel enabled) or kReverse (reverse channel enabled).  
  
DoubleSolenoid exampleDouble = new DoubleSolenoid(1, 2);  
  
exampleDouble.set(DoubleSolenoid.Value.kOff);  
exampleDouble.set(DoubleSolenoid.Value.kForward);  
exampleDouble.set(DoubleSolenoid.Value.kReverse);  

recommend creating private methods for each pneumatic to
idle()  
open()  
close()   

2019 Example  
for the Hatch Arm that extends and retracts  

> DoubleSolenoid hatchArm = new DoubleSolenoid(1, 2);  
>  
> public void execute() {  
> &nbsp;&nbsp;if (buttonPressed()) {  
> &nbsp;&nbsp;&nbsp;&nbsp;extendArm();  
> &nbsp;&nbsp;}  
> }
>    
> void extendArm() {  
> &nbsp;&nbsp;hatchArm.set(DoubleSolenoid.Value.kForward);  
> }  