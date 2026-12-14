# Exercises – Answer Sheet

### LIST OF EXERCISES

**Student name:** _ Sonika Pote Shrestha _
**Date:** _submission date_

The exercises count for 5% of the final grade (results 2% + reflection 3%). Completing the other track as well gives a bonus of +2%.

## How to fill in this sheet

1. Choose **one** track and tick it below.
2. For each exercise in your track, give:
   - **Result:** one or two screenshots, an output file or a link that shows the exercise works.
   - **Reflection:** about half a page that answers the three questions.
3. Put your screenshots and output files in [`figures/track-a/`](figures/track-a/) or [`figures/track-b/`](figures/track-b/) and link or embed them with relative paths, e.g. `![Exercise 1](figures/track-a/ex1_result.png)`.
4. For the bonus, also fill in the section of the other track. Delete the section of a track you did not do.

## Chosen track

- [X] **Track A – no programming:** the 5 initial exercises
- [ ] **Track B – advanced (programming needed):** cross-domain digital twin and sensor data integration
- [ ] **Bonus:** I completed both tracks

---

## Track A – no programming

### Exercise A1: _Visualizing existing data_

**Result**

![Exercise A1 result](figures/track-a/a1_result.png)
https://github.com/S-pote/3D_DT_Course/commit/1c4e1166574d09c1ff7e995fc85da2ddd101abb4
https://github.com/S-pote/3D_DT_Course/blob/main/midterm/figures/track-a/EX_1_1.png
https://github.com/S-pote/3D_DT_Course/tree/main/midterm/EX_1
_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I used TerraSculptor and Blender to visualise AHN elevation data and 3DBAG building data, respectively. I downloaded the terrain data and cropped it to my area of interest (AOI). I also downloaded the existing 3D building blocks covering the same area._
- **What did you struggle with, and how did you solve it?**
  _I did not encounter any major difficulties during this exercise. I followed the tutorial, and the steps worked as expected._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This exercise is useful for my digital twin because it provides an understanding of how to visualise existing terrain and building data in 3D. The AHN terrain and 3DBAG building blocks could be useful for creating the surrounding context._

### Exercise A2: _QGIS to Blender_

**Result**

![Exercise A2 result](figures/track-a/a2_result.png)
https://github.com/S-pote/3D_DT_Course/blob/main/midterm/figures/track-a/EX_2.png
https://github.com/S-pote/3D_DT_Course/tree/main/midterm/EX_2
_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I started in QGIS by selecting the site where we are proposing a new building for this exercise. I created its outline using the polygon tool and then imported the shapefile into Blender._
- **What did you struggle with, and how did you solve it?**
  _Along with the shapefile, I also imported a screenshot of the surrounding area as a background reference. Since it was an image, Blender could not recognise geographical reference points to position it accurately. I resolved this by manually adjusting the image through rotation and scaling until it aligned with the imported polygon._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _I may not directly use this workflow in my final digital twin because my project focuses on the existing surroundings rather than proposing a new building. However, the exercise helped me understand how spatial data from QGIS can be transferred into Blender for 3D modelling._

### Exercise A3: _3D building in Blender_

**Result**

![Exercise A3 result](figures/track-a/a3_result.png)
https://github.com/S-pote/3D_DT_Course/blob/main/midterm/figures/track-a/EX_3.png
https://github.com/S-pote/3D_DT_Course/tree/main/midterm/EX_3
_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I used the building footprint imported in the previous exercise and converted it into a 3D model by extruding the geometry in Blender. I also used the loop cut and subdivide tools to modify the geometry._
- **What did you struggle with, and how did you solve it?**
  _I had difficulty closing the faces. After extrusion, the bottom face was missing, leaving the mesh open rather than solid. I solved this by selecting the boundary vertices and using the F (Fill) command to create the missing face and close the mesh._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _I am not planning to create a new building for my digital twin, so I may not directly use this modelling workflow. However, understanding extrusion and mesh editing is useful for making adjustments to existing 3D building models if needed._

### Exercise A4: _OSM to 3D model_

**Result**

![Exercise A4 result](figures/track-a/a4_result.png)
https://github.com/S-pote/3D_DT_Course/blob/main/midterm/figures/track-a/EX_4.png
https://github.com/S-pote/3D_DT_Course/tree/main/midterm/EX_4
_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I downloaded the attributes within my area of interest using the QuickOSM plugin in QGIS and then imported the data into Blender for 3D visualisation._
- **What did you struggle with, and how did you solve it?**
  _While running the query in QuickOSM, I encountered an API error that prevented the data from downloading. I searched for the error and found that it could be a temporary server issue. I tried again after some time, and the download worked successfully._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _This exercise is useful for my digital twin. OSM data can help identify and represent surrounding features such as roads, pathways and other elements of the neighbourhood. _

### Exercise A5: _Twinmotion_

**Result**

![Exercise A5 result](figures/track-a/a5_result.png)
https://github.com/S-pote/3D_DT_Course/blob/main/midterm/figures/track-a/Ex_5.png
https://github.com/S-pote/3D_DT_Course/tree/main/midterm/EX_5
_Optional: link to an output file or online result._

**Reflection**

- **What did you do?**
  _I imported the OSM features, building models and landscape into Twinmotion and visualised them together to create a 3D representation of the area._
- **What did you struggle with, and how did you solve it?**
  _I had difficulty aligning the building models with the OSM features in Twinmotion. I went back to Blender, where I found it easier to adjust their positions. After making the adjustments, I prepared the landscape and other elements together in one file and imported them into Twinmotion._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _YI am not yet sure how I will use Twinmotion in my final digital twin. However, it could be useful for general 3D visualisation and shadow simulation. I will explore its usefulness further._

---

## Track B – advanced

### Exercise B1: Cross-domain digital twin

**Result**

![Exercise B1 result](figures/track-b/b1_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._

### Exercise B2: Sensor data integration

**Result**

![Exercise B2 result](figures/track-b/b2_result.png)

_Optional: link to your code, an output file or an online result._

**Reflection**

- **What did you do?**
  _Your answer here._
- **What did you struggle with, and how did you solve it?**
  _Your answer here._
- **How useful is it for your own digital twin? Will you use it in your final?**
  _Your answer here._
