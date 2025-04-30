moving platforms can seem very complicated (because they are) but adding them to a room is actually not complicated. woohee!

## step 1: the bobject
add in an obj_movingplatform and an obj_movingplatform_guide from the side. scale them both to your wanted width place them both in the desired spots.
make sure the obj_movingplatform_guide is the correct width otherwise it would be confusing
![platformguide1](https://github.com/user-attachments/assets/4a1bd518-718b-4f67-b403-f19e70f0a464)
## step 2: the creating code
open up your obj_movingplatform's creation code and paste this into it:
```
otherpointx = 
otherpointy = 
movespeed = 0.02
scr_calcplatformdir()
```
![platformguide2](https://github.com/user-attachments/assets/647dcbdc-6d5c-4a3c-8986-e951a339ab83)

go to your obj_movingplatform_guide and copy the position into the otherpointx and otherpointy because it doesn't fucking do anything itself because it's just a guide
![platformguide3new](https://github.com/user-attachments/assets/1bbc01d4-8e0b-4609-8c1b-e8c339359440)

if you want you can change how fast it moves. lowering movespeed changes how long it takes to move and increasing it makes it faster
## stop 3: you did it
you have succsess made moving platform

![platformguide4](https://github.com/user-attachments/assets/4c0e5ffc-78ac-4b50-84bd-4dcba746921e)