# Problem Definition
A boy in an upcoming Rangoli competition wants to show his talent of creating Rangoli with an interactive robot. The machine should draw accurate rangoli and work automatically, it should be user-friendly and portable. The machine should be able to draw 33 X 22 cm design dimensions by using 2-3 colours and the machine should be stationary and it should weigh less than 3 kg and it should cost less than Rs. 4000. The machine should draw geometric shapes using different colours by asking the user and even clean the rangoli drawn and it should indicate once the machine finishes drawing.

# Black Box
![black box](https://user-images.githubusercontent.com/46894997/52654232-97db5d80-2f17-11e9-8a06-a170dc9925a2.png)

# List of main functions:
* Draw Geometric designs.
* User chooses colour.
* indicate after completion.
* Cleaning the Rangoli drawn.

# User interaction System
### Storage
Steps|User Actions | system behavior|
-|-|-|
1||Indicate if powder is empty|
2|Load Powder||
3||Accept powder|
4||Store powder|

### Design Input
Steps|User Actions | system behavior|
-|-|-|
1|Give the design to the computer||
2||Accept design and generate code|
3||Upload the code|

### Drawing
Steps|User Actions | system behavior|
-|-|-|
1| Enter the required colour||
2||Accepts the input|
3||Adjust the colour dropping pen|
4||Design is drawn|

### Cleaning
Steps|User Actions | system behavior|
-|-|-|
1||Indicates that design is drawn|
2|Input if cleaning is required||
3||Accepts input|
4||Cleans the drawing|

# Functional Tree
![Function tree](https://user-images.githubusercontent.com/46894997/52640315-3c4fa680-2efc-11e9-85ab-7c31da9f127b.png)

# Glass Box Representation
![Glass box](https://user-images.githubusercontent.com/46894997/52653855-d91f3d80-2f16-11e9-84a9-530d3e9985a6.png)

# Morphological Chart
|Sl.no|Function|mean 1|mean 2|mean 3|mean 4|
|-----|--------|------|------|------|------|
|1|micro controller|arduino|raspberri|ARM processor|NXP|
|2|Actuation of movement of printing mechanism|Belt and pulley mechanism| Rack and Pinion mechanism|Slider crank Mechanism |couple mechanism|
|3|storage unit|cylindrical|cuboidal|Büchner funnel|Tray-shaped|
|4|pen shape|cylidrical|conical|broad tipped cylidrical|short tipped cylindrical|
|5|pen tip design|round tip|broad tip|cross tip|oval topped tip|
|6|pen movement|X-Y plane|step wise|uniform|- |
|7|image input and processing|inkspace|autodesk fusion 360|- |- |
|8|Motor driver expanstion|Motor Drivers|cnc shield|- |- |
|9|indication|Buzzer|LED|Display|Bluetooth notification|
 

# Conceptual Models
### conceptual design 1:
![Cd1](https://user-images.githubusercontent.com/46894997/52657669-2f907a00-2f1f-11e9-85d4-4af8952ec213.jpg)

### conceptual design 2:

![CM1](https://user-images.githubusercontent.com/46894997/52657106-e4299c00-2f1d-11e9-9ba5-9457d7795343.jpg)

### conceptual design 3:
![Cd3](https://user-images.githubusercontent.com/46894997/52677033-47352600-2f52-11e9-975e-74d8309df4ee.jpeg)

### conceptual design 4:
![cd 4](https://user-images.githubusercontent.com/46894997/52677035-4ac8ad00-2f52-11e9-8eb3-df3807f2e0fa.jpeg)





