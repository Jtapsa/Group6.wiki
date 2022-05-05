This week we just focused on getting this robot ready and running so most of the time we were in the fablab finishing the project. We faced many challenges and problems in the assembly process, like one of the rims breaking but we solved it by printing a new one which took several hours. We also broke our phone holder but didn't have the time required to print a new one so we ended up just kind of gluing it back together. We also made side panels to this robot so everything wasn't just kind of hanging out of the sides, the side panels were made out of cardboard at first but we decided to laser cut them out of wood board instead.

### Our more specific goal about week 5 and 6 was:
* Getting circuit connected 
* 3D Printing and laser cutting all needed components
* Getting movement code finished
* Building a robot and get everything ready


### Getting circuit connected: 

Joonas received help from Ivan and get circuit connected correctly.

&nbsp;

<img src="https://content.instructables.com/ORIG/FYE/ZO2I/J5CQ20QH/FYEZO2IJ5CQ20QH.jpg?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=3d940f280144fd0c526ca40ab053a6de" width="528" />

But then finding huge problems in testing.

### 3D Printing and laser cutting all needed components:

Eemeli was ill in week 5, so Joonas was 3D printing wheels and laser cutting body. 

laser cutting worked without problems, but just before starting to 3D print wheels, staff member in fablab says that wheel need little bit fine adjustment. It cannot be partly closed in both side, because it doesn't get enough support. So we cut partly closed section from second side.

This created unexpected problems.

3D design of wheels for printing

![image](https://user-images.githubusercontent.com/90451715/166246924-094fdc00-5ca3-42c5-b718-9e20b8a094b3.png)
 

Wheel and rims were modeled separately because they were made out of different kinds of plastics to increase the wheels friction

![image](https://user-images.githubusercontent.com/90451715/166248193-99a63af1-7531-4a03-b7f0-f0b7a145e7d7.png)
![image](https://user-images.githubusercontent.com/90451715/166248362-da08f672-8d63-4b37-82db-f0e284bcc9d6.png)

### Getting movement code finished:

Movement code need a lot of fine adjustment, because of delay of python code send strings to arduino. At the beginning moving was really unreliable and Arduino commands did not keep up with the camera movements and maked useless movements late, when those movements shouldn't been required anymore.

This required delay functions in arduino code and controlling next commands.

But in the end, it got to working ok.

Paper planing needed moments 
![IMG_4275](https://user-images.githubusercontent.com/73113013/166390798-b00b64f0-98b7-40f8-992e-e7fe259691a4.jpeg)



### Building a robot and get everything ready:

Photos of the assembly 

![photo6017121247961396934](https://user-images.githubusercontent.com/90451715/166256662-5c26bd3c-859f-4dad-9aaf-c807a9b1ff4d.jpg)
![photo6017121247961396935](https://user-images.githubusercontent.com/90451715/166256650-aaf7acd9-cf21-4cdc-a8fa-50b11c2f385f.jpg)
![photo1651503497](https://user-images.githubusercontent.com/90451715/166291976-f12f12f2-7ca1-425d-9963-5f4364b1690d.jpeg)
![photo1651503497 (1)](https://user-images.githubusercontent.com/90451715/166291990-0b91b6ce-e3b2-472a-851e-c413cb8c1827.jpeg)
![photo1651503497 (5)](https://user-images.githubusercontent.com/90451715/166292100-e742f303-19db-4b90-ac0d-e9a374b5962f.jpeg)
![photo1651503497 (4)](https://user-images.githubusercontent.com/90451715/166292123-09cda7ba-db90-4b1b-9315-b6accf87a19c.jpeg)

## Problems:

We faced couple major problems and there wasn't enough time to fix all of them.

Problems: 
* HC-05 = We found out that macbook, doesn't use same frequency than HC-05, so Joonas cannot connect hes computer to arduino using Bluetooth. This is because macbook use BLE bluetooth and HC-05 diifferent. This was big setback, because we know that we don't have enough time to get needed HC-10, connect it and test it working.

* 3D Printed wheels = We notice that cropped section from wheel, was more critical than we think.
![rengas4](https://user-images.githubusercontent.com/73113013/166386376-b804776a-f28d-4df6-9054-2c4717dd6d18.jpg)

* Other problems, which was told above.

### Solution: 

* HC-05 = We decide to control Arduino using usb, because lack of time. This required circuit connections changes.


![IMG_4274](https://user-images.githubusercontent.com/73113013/166390838-82e24a1f-ebcb-4622-9e87-bf37653ca390.jpeg)

<img width="663" alt="Screenshot 2022-05-05 at 21 17 37" src="https://user-images.githubusercontent.com/73113013/166988262-33de03bf-a09e-4001-9e81-5439da404313.png">


* 3D Printed wheels = Joonas and Eemeli created support structures to fill empty space between wheel and rims. Finding right size wasn't unproblematic, but fifth time worked! 

 
![rengas3](https://user-images.githubusercontent.com/73113013/166390048-7452c8c9-fcfd-4d3e-b189-770b0033a39b.jpg)

![Renkaat1](https://user-images.githubusercontent.com/73113013/166390042-16b2b503-f26e-437a-991a-b30a665c5635.jpg)

## Summary of Week:

Joonas: Printing wheels + rims, laser cutting body and other objects, connecting circuit, coding movement, building robot, writing documentation, testing everything.

Eemeli: Printig new rim + phone holder, laser cutting other objects, building robot, writing documentation, help testing.

Petri: documentation of the process, pictures etc.

Maria: Doing the documentation of the process.

## Time spend: 

Joonas : 6h coding, 7h printing, 3h laser cutting and design cuttings, 2h for changing circuit and testing it, 3h building robot, 6h writing document into GitHub.

Eemeli : 6h printing, 4 building robot, 3h writing documentation, 2h testing.

## What we learn:

Joonas: Coding movement and controlling 2 DC-motor, circuit connecting, 3D-printing, Laser cutting and design with inkScape, 

Eemeli: Building everything, 3D printing, testing 