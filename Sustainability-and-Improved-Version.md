

## Bluetooth:

Adding bluetooth by afterwards would been easy, but we decided to not add it, so you don't have to find us again new component (HC-10). But I know, which changes i would need to do for adding HM10 and get it working.

## Code: 

For code, i would need initialize enable pin for each motor to get it works.
&nbsp;
&nbsp;
&nbsp;
&nbsp;


<img width="469" alt="Screenshot 2022-05-05 at 20 42 34" src="https://user-images.githubusercontent.com/73113013/166981887-b6bcc8cb-7192-4e2b-8276-5df40e15c4cc.png">

&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;
&nbsp;

For inside void setup(), i have to set enable those two pins, so both motors get power.
&nbsp;
&nbsp;
&nbsp;
&nbsp;

<img width="415" alt="Screenshot 2022-05-05 at 20 42 06" src="https://user-images.githubusercontent.com/73113013/166981875-045eb04b-8e6b-4853-b8eb-6806db18bd7f.png">


## Circuit connections:

For circuit connections, i would have to this changes and add external power source, because currently it get power from usb.
&nbsp;
&nbsp;

![Screenshot 2022-05-05 at 20 44 50](https://user-images.githubusercontent.com/73113013/166982386-9b78209e-714e-4e59-bcee-73e6fd134c93.jpeg)

## Movement code:

For movement code i made changes so, it working much more smoothly now.

#### Old version: 

<img width="1020" alt="Screenshot 2022-05-02 at 23 14 54" src="https://user-images.githubusercontent.com/73113013/166319279-e283be08-557f-4c3e-ab81-26b94cf9164a.png">

Link to video: https://vimeo.com/705498373


#### Current:

<img width="816" alt="Screenshot 2022-05-06 at 16 14 49" src="https://user-images.githubusercontent.com/73113013/167139196-f2035d63-5876-4cec-ac4d-85da32c44c62.png">

Link to video: https://vimeo.com/706936174 

#### Code changes:

##### Problem (detecting other objects, than faces):

This is major problem and current version example video you can see that it detect invalid faces. Because in those, situations it don't calculate real face difference correctly and give invalid commands. This problem is from OpenVC neural network, so we can't improve that easily.

Solution: 

Instead of improving neural network, we get some improvement by adding minimum size of object, which can bee detected as face.

faces = face_cascade.detectMultiScale(gray, 1.1, 6, minSize=(150, 150), flags=cv2.CASCADE_SCALE_IMAGE)

I also try to add eye detecting to choose, which are faces and which not. But again OpenCV neural network didn't work perfectly and it dected 10-12 eyes in same face.. 

##### Problem (Python code send too much command to Arduino):

Because of Arduino recive to much commands, it get expired commands and don't recognize that robot have moved enough in real.

Solution: 

Creating loop in Python code. I can't use time.sleep(), because otherwise video isn't real time and enable invalid commands. Loop controlling that only every fifth time code can reach loop, where commands are sended to Arduino.


<img width="638" alt="Screenshot 2022-05-06 at 17 50 20" src="https://user-images.githubusercontent.com/73113013/167157879-570f3def-6f0b-49ae-903d-6ae75bdb57a9.png">


Also Arduino code controlling that previous commands can't be implement too many times in row. 


<img width="285" alt="Screenshot 2022-05-06 at 17 53 46" src="https://user-images.githubusercontent.com/73113013/167158229-04a3b4e3-ea1c-428e-b9cd-c25a797f45fd.png">

##### Problem (Not smooth moving):

Solution: 

Creating also alternatives commands like go right and also go right little etc. by controlling delay parametres in Arduino code


<img width="290" alt="Screenshot 2022-05-06 at 17 58 06" src="https://user-images.githubusercontent.com/73113013/167159052-12e4f2f5-b059-4c83-ba5b-e48de7349702.png">



## Sustainability:

To sustainability i would have now couple improvements, if i was doing project again.  

### Body: 

For body i wouldn't need as many wood pillar anymore, because body could support itself and phone. Back, front and side walls, would been recessed into below and top base. For code section, where is all needed inkscape files, there is directly updated versions, which i made. We could have been print our body again, but i we talk about sustainability, it would been kind of wasting materials.

Back wall is still united. But side and front walls would been combination of 3 different size pillars. 

Pillars solution, because it looks nice and it would also save materials and that way be more sustainability. 

In current version we used pillar only in front, this way: 

&nbsp;
&nbsp;
&nbsp;
&nbsp;
<img width="345" alt="Screenshot 2022-05-05 at 21 50 30" src="https://user-images.githubusercontent.com/73113013/167013916-2c5aaf3e-d705-4d15-90c1-4d9f18a17674.png">

&nbsp;
&nbsp;
&nbsp;
&nbsp;
 
In Improved version pillars are structured this way:

Colors representing which size of pillars comes, which towards. And size is actual size of pillars.

&nbsp;
&nbsp;
&nbsp;
&nbsp;

<img width="411" alt="Screenshot 2022-05-05 at 22 52 46" src="https://user-images.githubusercontent.com/73113013/167015761-9f5105dc-e92a-4ce9-8427-a7739167462e.png">

&nbsp;
&nbsp;
&nbsp;
&nbsp;

But in printing version holes are all same size, as an exception yellow pillars, which have too small by itself.

&nbsp;
&nbsp;

<img width="484" alt="Screenshot 2022-05-05 at 22 55 38" src="https://user-images.githubusercontent.com/73113013/167016189-b94d28b6-566c-42c3-aaa3-3821b444b334.png">

&nbsp;
&nbsp;

Pillars structure (corner squares will be cut of in laser printing): 

&nbsp;
&nbsp;

<img width="120" alt="Screenshot 2022-05-05 at 23 16 50" src="https://user-images.githubusercontent.com/73113013/167018800-8fed2629-de93-4a5d-a4ce-23c82270942a.png">

### Wheels: 

In afterwards, i would considering in sustainability point of view maybe buyed back wheels, instead of 3D-printing those. Because 3D-printed wheels start to decompose very quickly, so you have to re print those often.

&nbsp;
&nbsp;

![IMG_4287](https://user-images.githubusercontent.com/73113013/167020473-0a3a13fb-20c1-4d70-9e27-ebce0e440d66.JPG)

## Summarize

Needed components to this version:

* 2 DC-motor 
* H-bridge
* two 3D-printed wheels
* 3D-printed phone holder
* Laser cut base and below plate + decorations
* 360 degree free moving wheel
* Arduino Uno 
* Breadboard
* Additional power source
* HM10 (if you have MacBook) HC-05 works otherwise 
* Jumpers cable


#### By Joonas
