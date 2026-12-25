# On-road semantic mapping

[Project overview](../README.md) · [All records (CSV)](../results/field-study.csv) · [Interactive viewer](https://guoyangzhao.github.io/projects/ts1m/#real)

The labels on the map match the IDs in Supplementary Table 1. Each entry pairs a camera crop with the road context supplied to Qwen3.5. SigLIP2 predicts the sign category from the crop. Qwen3.5 generates a rule from the crop and scene description. Camera–LiDAR registration associates both outputs with a point in the 3D map.

![Vehicle sensors, 1.4 km campus route and 34 sign locations](fig/real-world.png)

These are recorded model outputs. We preserve their wording, including errors. The study does not evaluate rule correctness, detection failures, temporal consistency or localization error. The generated text is unsuitable for driving guidance.

| ID | Camera crop | Scene | SigLIP2 prediction | Qwen3.5 output |
|---:|:---:|---|---|---|
| 1 | <img src="fig/signs/1.jpg" alt="Sign 1" width="84"> | Vehicle traveling on a curved road segment. | Parking | Parking is permitted only within the designated parking area indicated by the sign and must not obstruct traffic. |
| 2 | <img src="fig/signs/2.jpg" alt="Sign 2" width="84"> | Vehicle navigating a curving road segment. | Maximum Speed Limit 25 | Vehicles must not exceed a maximum speed of 25 km/h when driving on this road. |
| 3 | <img src="fig/signs/3.jpg" alt="Sign 3" width="84"> | Vehicle is driving through a curved portion of the road. | No Parking | Stopping or parking is strictly prohibited on this road sections. |
| 4 | <img src="fig/signs/4.jpg" alt="Sign 4" width="84"> | A road user is traveling around a curved roadway segment. | Maximum Speed Limit 25 | Drivers must comply with the 25 km/h speed limit on this road segment. |
| 5 | <img src="fig/signs/5.jpg" alt="Sign 5" width="84"> | Vehicle traveling on a curved road segment. | Pedestrian Crossing | Drivers must slow down and yield to pedestrians at the designated pedestrian crossing. |
| 6 | <img src="fig/signs/6.jpg" alt="Sign 6" width="84"> | Vehicle is driving through a curved portion of the road. | Maximum Speed Limit 25 | Vehicles must not exceed a maximum speed of 25 km/h when traveling on this road segment. |
| 7 | <img src="fig/signs/7.jpg" alt="Sign 7" width="84"> | Vehicle navigating a curving road segment. | Pedestrian Crossing | Drivers are required to yield to pedestrians crossing the road at the marked pedestrian crossing. |
| 8 | <img src="fig/signs/8.jpg" alt="Sign 8" width="84"> | Vehicle traveling on a right-angle road segment. | Yield | Drivers must yield the right of way to other vehicles or pedestrians when approaching the intersection. |
| 9 | <img src="fig/signs/9.png" alt="Sign 9" width="84"> | Vehicle is approaching a right-angle turn section. | Pedestrian Crossing | Drivers must slow down and yield to pedestrians at the designated pedestrian crossing. |
| 10 | <img src="fig/signs/10.jpg" alt="Sign 10" width="84"> | Vehicle navigating a curving road segment. | Parking | Parking is permitted only within the designated parking area indicated by the sign and must not obstruct traffic. |
| 11 | <img src="fig/signs/11.jpg" alt="Sign 11" width="84"> | Vehicle traveling on a straight road segment. | Emergency Station | Vehicles must not obstruct access to the emergency station and should yield to pedestrians and vehicles in the vicinity of the station. |
| 12 | <img src="fig/signs/12.jpg" alt="Sign 12" width="84"> | The vehicle is traveling on a straight stretch of road. | Parking | Parking is permitted in the designated area indicated by the parking sign. |
| 13 | <img src="fig/signs/13.jpg" alt="Sign 13" width="84"> | A road user is driving along a linear road segment. | Pedestrian Crossing | Drivers must slow down and yield to pedestrians at the designated pedestrian crossing. |
| 14 | <img src="fig/signs/14.jpg" alt="Sign 14" width="84"> | The vehicle is traveling on a straight stretch of road. | No Parking | Stopping or parking is prohibited on this road segment. |
| 15 | <img src="fig/signs/15.jpg" alt="Sign 15" width="84"> | Vehicle traveling on a straight road segment. | Parking | Parking is permitted in the designated area indicated by the parking sign. |
| 16 | <img src="fig/signs/16.png" alt="Sign 16" width="84"> | Vehicle is advancing along a straight traffic lane. | Bicycle Lane | Motor vehicles are not permitted to enter or use the designated bicycle lane, which is reserved exclusively for bicycle traffic. |
| 17 | <img src="fig/signs/17.jpg" alt="Sign 17" width="84"> | The vehicle is traveling on a straight stretch of road. | Emergency Station | Stopping or parking is restricted in the vicinity of the emergency station to ensure unobstructed access for emergency vehicles and pedestrians. |
| 18 | <img src="fig/signs/18.jpg" alt="Sign 18" width="84"> | Vehicle is advancing along a straight traffic lane. | No Honking | The use of vehicle horns is prohibited in this area except in situations where it is necessary to avoid immediate danger. |
| 19 | <img src="fig/signs/19.jpg" alt="Sign 19" width="84"> | Vehicle traveling on a cross intersection. | Parking | Parking is permitted at the intersection in accordance with the conditions indicated by the parking sign. |
| 20 | <img src="fig/signs/20.jpg" alt="Sign 20" width="84"> | Vehicle is entering a cross-shaped intersection area. | Parking | Drivers seeking underground parking should follow the left-pointing arrow toward the indicated parking facility. |
| 21 | <img src="fig/signs/21.jpg" alt="Sign 21" width="84"> | Vehicle is approaching the center of a cross intersection. | Yield Here to Pedestrians | Vehicles must yield the right of way to pedestrians at the designated location within the intersection. |
| 22 | <img src="fig/signs/22.jpg" alt="Sign 22" width="84"> | The vehicle is driving across a crossroad junction. | No Honking | The use of vehicle horns is prohibited at the intersection except when necessary to prevent immediate danger. |
| 23 | <img src="fig/signs/23.jpg" alt="Sign 23" width="84"> | Vehicle traveling on a cross intersection. | No Parking in Zone | Parking is prohibited within the designated zone at the intersection as indicated by the sign. |
| 24 | <img src="fig/signs/24.jpg" alt="Sign 24" width="84"> | The vehicle is driving across a crossroad junction. | Pedestrian Crossing | Vehicles are required to yield to pedestrians using the designated pedestrian crossing at the intersection. |
| 25 | <img src="fig/signs/25.jpg" alt="Sign 25" width="84"> | Vehicle is entering a cross-shaped intersection area. | Maximum Speed Limit 15 | Vehicles must not exceed the maximum speed limit of 15 as indicated by the speed limit sign at the intersection. |
| 26 | <img src="fig/signs/26.jpg" alt="Sign 26" width="84"> | Vehicle is approaching the center of a cross intersection. | Maximum Speed Limit 15 | Vehicles are required to comply with the maximum speed limit of 15 when traveling through the intersection. |
| 27 | <img src="fig/signs/27.jpg" alt="Sign 27" width="84"> | Vehicle traveling on a curved road segment. | Pedestrian Crossing | Vehicles are required to yield to pedestrians using the designated pedestrian crossing on the curved road segment. |
| 28 | <img src="fig/signs/28.png" alt="Sign 28" width="84"> | A car is traveling through a curved section of roadway. | Pedestrian Crossing | Drivers must yield the right of way to pedestrians at the designated pedestrian crossing along the curved road. |
| 29 | <img src="fig/signs/29.jpg" alt="Sign 29" width="84"> | The vehicle is moving through a curved road environment. | Parking | Parking is permitted on the curved road segment in accordance with the conditions indicated by the parking sign. |
| 30 | <img src="fig/signs/30.jpg" alt="Sign 30" width="84"> | Vehicle is negotiating a curved roadway section. | Sidewalk | Motor vehicles are not permitted to enter or use the sidewalk, which is reserved exclusively for pedestrian use. |
| 31 | <img src="fig/signs/31.png" alt="Sign 31" width="84"> | Vehicle traveling on a curved road segment. | Maximum Speed Limit 15 | Vehicles must not exceed the maximum speed limit of 15 as indicated by the speed limit sign on the curved road segment. |
| 32 | <img src="fig/signs/32.png" alt="Sign 32" width="84"> | The vehicle is moving through a curved road environment. | Emergency Station | Stopping or parking is restricted in the vicinity of the emergency station to ensure unobstructed access for emergency vehicles. |
| 33 | <img src="fig/signs/33.png" alt="Sign 33" width="84"> | A car is traveling through a curved section of roadway. | Maximum Speed Limit 15 | Vehicles are required to comply with the maximum speed limit of 15 when traveling along the curved road segment. |
| 34 | <img src="fig/signs/34.jpg" alt="Sign 34" width="84"> | The vehicle is moving through a curved road environment. | Road Work | Vehicles are required to proceed with caution and comply with temporary traffic regulations in areas affected by road work. |
