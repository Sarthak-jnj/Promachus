---

Title : Mosh
Author : Sarthak Juneja
Description : A small scale custom built drone on ESP32 architecture. Ultra light in weight, affordable, ideal first build and not painful to break. It uses cheap brushed motors and easily available sensors. Battery is one thing a little hard to get the exact one, but there is enough headroom for something a few grams heavier, I aimed for a Sub-50 gram build.
Created at: 2026-11-17
---

# Day 1: Starting Promachus by defining the Project requirements 

_Time spent: 1.5h_

So I began work on Promachus in a similar way to Mosh. I started out by defining the requirements of the drone on a notebook. This includes it's flight characteristics and functions. I utilized Gemini to help along with me in finding details about fixed wing aircraft. I also did a small estimation using the Lift formula and desmos to find the efficient angle of nacelles for an STOL approarch, even tho the design I thought of later adds rotation about a 3rd axis that I didn't factor in the estimation.I did however find an approximate angle ideal for the nacelles for most part. Furthermore I checked up online to get an estimation of physical proportions for my designated functions and features and adjusted them accordingly. I initially planned to go with an V-22 Osprey like design with a third tail rotor, but it had it's unique problems of wing flex or very high takeoff speed, so after some redrawns I went with a quadcopter design, not a conventional one. 

What I designed is a fixed wing drone (Imagine a B-34's sillhoute) with long arms connecting behind the main wing as support structures for the fuselage and motors during Hover mode with a linear actuator connected to pull the wing root back and push the wingtip ahead (Triangle configuration with the support arms being slightly longer than the wings), while the tails opens to release two smaller propellers , one each side. converting the Flat fixed wing design into an assymetrical quadcopter for VTOL. I also intend to add a working FPV camera, cargo bay and landing gear while also giving it atleast 40-50% of it's own weight in payload capacity.

This configuration adds immense control authority as comapred to standard V-22 oseprey RC models while also fixing some problems of the actual Osprey.

Added to this I also set up the repository today.

![Desmos IMG](https://cdn.hackclub.com/01a256e1-a394-7be8-92ee-c3d67f9c008e/IMG20261208203802.jpg)
![Notebook IMG](https://cdn.hackclub.com/01a256aa-abaf-7542-8e15-3ab642ed8431/IMG_20261208_223810.jpg)

**Total time spent : 1.5 hours**

---

# Day 2: Notebook designing the body

_Time spent: 1.2h_

What I worked on today was deciding how will my drone achieve the exact Mission requirements I defined earlier. I am reluctant to start any real work until I have an idea as for what I am doing, this project doesn't have the liberty of making mistakes such as my previous one and I would be incorporating a lot of mechanical systems with strict weight budget, So I'll need to ensure I have an idea of what I'm doing or it'll be a very expensive whole through my pocket. So what i did today was define the strcture and design of the drone. 

The basic idea is that it will morph by bending it's main flight wings in the direction of the bow while opening it's tail to extend back and reveal 2 smaller arms with small propellers to give it a quadcopter control. This will be in **Hover mode**, the other one being the **Cruise mode**. I plan to keep the COG centred in the same place by the cancelling out the weight distribution by the opposite motion of tail and wings. But the first problems I face is that any arm and motors stored in the tail would be significantly shorter and lever arm and strength than the primary front motors to prevent making it tail heavy. I might need to dynamically move the whole tail propulsion system during the tail split, just so the COG remains relatively centred during flight. Furthermore I would need to keep the COG significantly closer to the front motors so the back ones retain some authority in balancing the aircraft. I will also design the drone in 3 separate layers , the skin, which would be incredibly thin to save weight, the skin support structure, which would be modular cage with the sole purpose of supporting the skin itself from bending during heavy loads and acting as a crumple zone for the main skeleton, which would be the main frame that houses the battery and electronics and DOES NOT dynamically morph like the other parts (mostly). Also to shed weight I might need to use a single nacelle-servo, which would limit me in yaw authority during hover, or I can ofc choose dual motor setup which allows differential vector setup for more efficient and authorotative yaw control. I have still not decided what I will do with the landing gear and cargo bay. another thing for the wings I might need to add an additional structural support bar to support the wings and also assist as a guidance bar with only 1 DOF (roation about Y axis); this should prevent the wings from bending too much and burning the linear actuator from friction during transition, this is because the linear actuator will be heavy, and hence will manage the whole transition deal itself and alone.

Another hypothetical design I had considered was using a single mlinear actuator motor with threaded core to control various things by adding a lightweight gearbox and clutch system. I will look into thi system and might asve it for a future build.

![NB IMG 1](https://cdn.hackclub.com/01a25be8-579c-7cd1-b422-54be0a4c43d2/IMG20261209231248.jpg)
![NB IMG 2](https://cdn.hackclub.com/01a25be8-54a8-79e3-9781-742aebe201aa/IMG20261209231300.jpg)

(Sorry for the rought diagram, I was using my brain and phone for most parts lol)

**Total time spent : 1.2 hours**

---

# Day 3: MARKET SEARCH TIME

_Time spent: 1.3h_

Well so today's day I spent majorly oonline trying to find some parts. While I know I haven't even designed the drone itself so far, I went ahead a selected a few parts like the servo motors and Linear actuator, since I can roughly estimate the weight and build my design according to these, Knowing the weight constraints I tried to acrifice a little pushing force on the actuator while ensuring I still have enough overhead and also found as light as possible servo motors and main engine motors. Also had to ensure the main motors are efficient and light due to the 1.5 kg weight budget. I might need to change some things If i run into weight trouble, but this gives me an estimate dimensions of the parts.

So what I did was drop an N20-M4 x 55 12V 200RPM Coarse and Long Reduction Motor in my cart for linear actuator (If I have the budget I will upgrade it to a proper actuator), and added a small Pro-Range OS90R 4.8V 1.3kg.cm Analog Servo Motor for the cargo bay door, 2 bigger metal geared TowerPro MG995 Metal Gear Servo Motor (360° Continuous Rotation) for the main nacelles and would probably use GEPRC - SPEEDX2 2809 1280KV Motor that has a decent 3+ g/W efficiency, Tho I have chosen slighly overpowered parts, so I will absolutely tighten the constraints before actually bring in something.

![Robu.in IMG 1](https://cdn.hackclub.com/01a26451-fb7d-7113-b042-2e975d2b9132/Screenshot%202026-12-11%20142515.png)
![Robu.in IMG 2](https://cdn.hackclub.com/01a26451-fab3-7bf7-b213-c1bc51c6e06e/Screenshot%202026-12-11%20142503.png)
![Robu.in IMG 3](https://cdn.hackclub.com/01a26451-fa0b-7b1a-8cb5-6569c23150a4/Screenshot%202026-12-11%20142436.png)

**Total time spent : 1.3 hours**

# Day 4: CAD Modelling for the fuselage

_Time spent: 2h_

Uhh yeah so I completely obliterated my time and still managed to just frustrate me. What I intended for the day is to start the CAD work and develop a little of the fuselage using one of the configurations I had earlier decided. The way I usually make the nose is by drawing it's crosssection In all three axes and using lost tool between two of these surfaces while using the third as a guide rail. But even in past attmepts I have tried, i always face the same issue. If i try to do it for half of the nose and then mirror it to the other side, The loft ends up not properly blending the nose , it just creates a verticle crease even if the splines are blended, because the portions that are far away from either surface is not restricted to be exactly flat with the rail. On the other hand doing it for the whole face makes a weird knot on one side always that turns the model microscopically up and around itself and prevents me from using any tool like shell at all, also might trouble a 3d printer so is useless. I tried watching some tutorials and tried different timeline or combinations of rails and faces, but to no avail it didn't give me any result. In the end I couldn't finish the nose at all. I think I'm gonna go back to drawing board for now.

![Fusion IMG 1](https://cdn.hackclub.com/01a26a6d-be6c-7deb-9351-b5e29346be45/Screenshot%202026-12-12%20185117.png)
![Fusion IMG 2](https://cdn.hackclub.com/01a26a6d-bf18-76d0-9e70-893a54f3f5cf/Screenshot%202026-12-12%20185222.png)
![Fusion IMG 3](https://cdn.hackclub.com/01a26a6d-bfd9-785c-894d-e4cf681f7df9/Screenshot%202026-12-12%20185313.png)
(This is the issue ^)
![Fusion IMG 4](https://cdn.hackclub.com/01a26a6d-c091-713c-aa42-608ff6bcc02f/Screenshot%202026-12-12%20185327.png)

**Total time spent : 2 hours**

---

# Day 5: Back to the drawing board

_Time spent: 1.3h_

`Yeah lemme work on the text with my excillent english`

**Total time spent : 1.3 hours**

---

# Day 6: Just a lil bit more Planning

_Time spent: 1.6h_

`Ok I'll just do Ts later it's too tedious 🫩`

**Total time spent : 1.6 hours**

---

# Day 7: I'll write on sunday

_Time spent: 2h_

`Ok I'll just do Ts later it's too tedious 🫩`

**Total time spent : 2 hours**

---

# Day 8: I'll write on sunday

_Time spent: 1.2h_

`Ok I'll just do Ts later it's too tedious 🫩`

**Total time spent : 1.2 hours**

---

# Day 9: I'll write on sunday

_Time spent: 2.2h_

`Ok I'll just do Ts later it's too tedious 🫩`

**Total time spent : 2.2 hours**

---

# Day 10: I'll write on sunday

_Time spent: 3h_

`Ok I'll just do Ts later it's too tedious 🫩`

**Total time spent : 3 hours**

---


# Day 11: I'll write on sunday

_Time spent: 1.5h_

`Ok I'll just do Ts later it's too tedious 🫩`

**Total time spent : 1.5 hours**