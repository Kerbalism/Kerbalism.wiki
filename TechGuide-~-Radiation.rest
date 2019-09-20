.. _settings: ../Settings
.. |RadiationField| image:: common_img/rdr/belts-3.png

|RadiationField|

Modding Kerbalism's Radiation Model
---------------
A *RadiationModel* defines the signed distance function parameters that determine the shapes of the inner belt, outer belt and magnetopause. The model can be assigned to one or more celestial bodies using *RadiationBody*.

A belt is a torus with a distance, a radius and a deform_xy parameter. Distance defines the distance from the section center to the center of the body. The radius defines the size of the section. With deform_xy you can stretch or flatten the torus (1 is a perfect circle).
From that torus, you can substract another torus border, it has the same parameters.

You can use this page to tweak the values and see what it is going to look like in the game: https://www.desmos.com/calculator/rxhsef6cxq

The magnetopause is simply a sphere, possibly deformed along the *body->star* vector to define a magnetotail.

All values are in body radii.

+--------------------+-------------------------------------------------------------------------------+---------+
| PROPERTY           | DESCRIPTION                                                                   | DEFAULT |
+====================+===============================================================================+=========+
| name               | Unique name for the radiation model                                           |         |
+--------------------+-------------------------------------------------------------------------------+---------+
| has_inner          | True if the model has an inner radiation belt                                 | false   |
+--------------------+-------------------------------------------------------------------------------+---------+
| inner_dist         | Inner belt torus *a* radius                                                   |         |
+--------------------+-------------------------------------------------------------------------------+---------+
| inner_radius       | Inner belt torus *b* radius                                                   |         |
+--------------------+-------------------------------------------------------------------------------+---------+
| inner_compression  | Deform space along the *body->star* vector, in direction of the star          | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| inner_extension    | Deform space along the *body->star* vector, in opposite direction of the star | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| inner_quality      | Quality of border for rendering purposes, only influence pre-computation time | 30.0    |
+--------------------+-------------------------------------------------------------------------------+---------+
| inner_deform       | Deform the surface using a sum of sine waves                                  | 0.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| has_outer          | True if the model has an outer radiation belt                                 | false   |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_dist         | Outer belt torus *a* radius                                                   |         |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_radius       | Outer belt torus *b* radius                                                   |         |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_compression  | Deform space along the *body->star* vector, in direction of the star          | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_extension    | Deform space along the *body->star* vector, in opposite direction of the star | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_border_start | Outer belt border extension at the origin                                     | 0.1     |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_border_end   | Outer belt border extension at the domain boundary                            | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_deform       | Deform the surface using a sum of sine waves                                  | 0.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| outer_quality      | Quality of border for rendering purposes, only influence pre-computation time | 40.0    |
+--------------------+-------------------------------------------------------------------------------+---------+
| has_pause          | True if the model has a magnetopause                                          | false   |
+--------------------+-------------------------------------------------------------------------------+---------+
| pause_radius       | Magnetopause radius                                                           |         |
+--------------------+-------------------------------------------------------------------------------+---------+
| pause_compression  | Deform space along the *body->star* vector, in direction of the star          | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| pause_extension    | Deform space along the *body->star* vector, in opposite direction of the star | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| pause_height_scale | Deform space along the magnetic axis vector                                   | 1.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| pause_deform       | Deform the surface using a sum of sine waves                                  | 0.0     |
+--------------------+-------------------------------------------------------------------------------+---------+
| pause_quality      | Quality of border for rendering purposes, only influence pre-computation time | 20.0    |
+--------------------+-------------------------------------------------------------------------------+---------+

Radiation Body
--------------
The *RadiationBody* associates a *RadiationModel* to a celestial body and defines the radiation contribution inside the zones delimited by the signed distance function. Radiation values in a zone can be negative, that is usually the case for a magnetopause's contribution.

+----------------------+------------------------------------------------------------------+---------+
| PROPERTY             | DESCRIPTION                                                      | DEFAULT |
+======================+==================================================================+=========+
| name                 | Name of the celestial body                                       |         |
+----------------------+------------------------------------------------------------------+---------+
| model                | Name of the *RadiationModel* associated                          |         |
+----------------------+------------------------------------------------------------------+---------+
| radiation_inner      | Radiation contribution inside the inner belt, in rad/h           |         |
+----------------------+------------------------------------------------------------------+---------+
| radiation_outer      | Radiation contribution inside the outer belt, in rad/h           |         |
+----------------------+------------------------------------------------------------------+---------+
| radiation_pause      | Radiation contribution inside the magnetopause, in rad/h         |         |
+----------------------+------------------------------------------------------------------+---------+
| reference            | Index of the body used to determine radiation fields orientation | the Sun |
+----------------------+------------------------------------------------------------------+---------+
| geomagnetic_pole_lat | Latitude of the geomagnetic north pole on the planets surface    | 90.0    |
+----------------------+------------------------------------------------------------------+---------+
| geomagnetic_pole_lon | Longitude of the geomagnetic north pole on the planets surface   | 0.0     |
+----------------------+------------------------------------------------------------------+---------+
| geomagnetic_offset   | Offset of the geomagnetic field from the center of the body      | 0.0     |
|                      | along the axis of the geomagnetic field (in body radius)         |         |
+----------------------+------------------------------------------------------------------+---------+
| radiation_surface    | Radiation emitted on the surface of the body, in rad/h           | 0.0     |
+----------------------+------------------------------------------------------------------+---------+
| solar_cycle          | Duration of the activity cycle with varying radiation intensity  | 0.0     |
+----------------------+------------------------------------------------------------------+---------+

Radiation is *computed* at a point by walking the *body chain* and summing all contributions for that point from all the fields overlapping with that point. When the top of the chain is reached the radiation value parameter *ExternRadiation* from the settings_ file is added.

Using ``geomagnetic_pole_lat``, ``geomagnetic_pole_lon`` and ``geomagnetic_offset`` it is possible to create rather interesting radiation field configurations ()

``radiation_surface`` is calculated to all visible bodies and decreases with distance, following the inverse square law.

``solar_cycle`` defines the lenght of the interval with varying degrees of solar activity. Our (real) sun has a cycle of 11 years during which the frequency and intensity of coronal mass ejection (CME) events vary to some degree. Kerbalism uses a pseudo-erratic function (https://www.desmos.com/calculator/tyuqgdk4jh) to calculate a sun activity value for any given point in time, which is used to increase or decrease frequency and intensity of storms as well as the intensity of the surface radiation of a sun.