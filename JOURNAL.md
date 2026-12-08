---

Title : Mosh
Author : Sarthak Juneja
Description : A small scale custom built drone on ESP32 architecture. Ultra light in weight, affordable, ideal first build and not painful to break. It uses cheap brushed motors and easily available sensors. Battery is one thing a little hard to get the exact one, but there is enough headroom for something a few grams heavier, I aimed for a Sub-50 gram build.
Created at: 2026-11-17
---

# 12/08/2026: Starting Promachus by defining the Project requirements 

_Time spent: 1.5h_

So I began work on Promachus in a similar way to Mosh. I started out by defining the requirements of the drone on a notebook. This includes it's flight characteristics and functions. I utilized Gemini to help along with me in finding details about fixed wing aircraft. I also did a small estimation using the Lift formula and desmos to find the efficient angle of nacelles for an STOL approarch, even tho the design I thought of later adds rotation about a 3rd axis that I didn't factor in the estimation.I did however find an approximate angle ideal for the nacelles for most part. Furthermore I checked up online to get an estimation of physical proportions for my designated functions and features and adjusted them accordingly. I initially planned to go with an V-22 Osprey like design with a third tail rotor, but it had it's unique problems of wing flex or very high takeoff speed, so after some redrawns I went with a quadcopter design, not a conventional one. 

What I designed is a fixed wing drone (Imagine a B-34's sillhoute) with long arms connecting behind the main wing as support structures for the fuselage and motors during Hover mode with a linear actuator connected to pull the wing root back and push the wingtip ahead (Triangle configuration with the support arms being slightly longer than the wings), while the tails opens to release two smaller propellers , one each side. converting the Flat fixed wing design into an assymetrical quadcopter for VTOL. I also intend to add a working FPV camera, cargo bay and landing gear while also giving it atleast 40-50% of it's own weight in payload capacity.

This configuration adds immense control authority as comapred to standard V-22 oseprey RC models while also fixing some problems of the actual Osprey.

Added to this I also set up the repository today.

![Desmos IMG](https://cdn.hackclub.com/01a256e1-a394-7be8-92ee-c3d67f9c008e/IMG20261208203802.jpg)
![Notebook IMG](https://cdn.hackclub.com/01a256aa-abaf-7542-8e15-3ab642ed8431/IMG_20261208_223810.jpg)

**Total time spent: 1.5 hours**