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
![Function tree](https://user-images.githubusercontent.com/46894997/52688247-96dc1780-2f7b-11e9-9144-fa60ac63c1f7.png)
# Glass Box Representation
![Glass box](https://user-images.githubusercontent.com/46894997/52914895-bcf31600-32f3-11e9-8549-ebb908f8a97c.png)
# Morphological Chart
|Sl.no|Function|mean 1|mean 2|mean 3|mean 4|
|-----|--------|------|------|------|------|
|1|image input and processing|inkspace|autodesk fusion 360|pre-defined programme |- |
|2|Movement of the pen|Belt and pulley mechanism| Rack and Pinion mechanism|Slider crank Mechanism |4-bar mechanism|
|3|Choosing colour|switches|Manually adjusting|Bluetooth signal|-|
|4| Adding colour|drop powder in inside the design points| Use of broad tip |-|-|
|5|Storage|cylidrical|conical|broad tipped cylidrical|short tipped cylindrical|
|6| tip design|round tip|broad tip|cross tip|oval topped tip|
|7| Indication| LED | Buzzer | Display | Bluetooth Notification |
|8| Cleaning| Brush | Roller | Spray Water|-|


 

# Conceptual Models
### conceptual design 1:
![Cd1](https://user-images.githubusercontent.com/46894997/52657669-2f907a00-2f1f-11e9-85d4-4af8952ec213.jpg)
![dropping design](https://user-images.githubusercontent.com/46894997/52913744-1d2f8b00-32e7-11e9-8073-0a7b2c6b245f.jpeg)

### conceptual design 2:
![cd3](https://user-images.githubusercontent.com/46894997/52914634-dba3dd80-32f0-11e9-8ea2-f0302f350313.jpeg)


### conceptual design 3:
![4](https://user-images.githubusercontent.com/46894997/52913747-1ef94e80-32e7-11e9-95ec-48d8d91a3c83.jpeg)

### conceptual design 4:
![cm2](https://user-images.githubusercontent.com/46894997/52913749-20c31200-32e7-11e9-9f2b-35184cd42693.jpeg)





