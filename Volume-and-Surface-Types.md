This program can calculate different types of volume and surface area related to molecular structures.

For clarity, we are defining here the different types of volume and surface.

# Types of surface

* The **van der Waals surface** (**S<sub>vdw</sub>**) is simply the surface defined by atoms if they were rigid spheres with a van der Waals radius (for more information see [Van der Waals surface](https://en.wikipedia.org/wiki/Van_der_Waals_surface)).

* The **probe accessible surface** (**S<sub>acc</sub>**) is the surface defined by the center of a spherical probe rolling around the atoms. It is related to the concept of solvent accessible surface (or Lee-Richards surface) where the probe would be a solvent molecule like water (see [Solvent accessible surface](https://en.wikipedia.org/wiki/Accessible_surface_area)).

* The **probe excluded surface** (**S<sub>exc</sub>**) is the surface defined by the contact point of a spherical probe rolling around the atoms. It is related to the concept of solvent excluded surface (or Connolly surface or "molecular surface") where the probe would be a solvent molecule like water (see [Solvent excluded surface](https://en.wikipedia.org/wiki/Accessible_surface_area#Relation_to_solvent-excluded_surface)).

Note that when a cavity is present inside the molecular structure and isolated from the outside (i.e. the probe cannot enter the cavity from outside), there are special considerations that are further discussed below.

The image below gives a general idea of the three types of surfaces seen in 2D:

<img src="https://user-images.githubusercontent.com/65511614/100398355-79901480-304e-11eb-81df-22b018b6dcea.png" alt="surface types" width="627" height="408">

# Types of volume
There are two main categories of volume with several variants or subcategories: 
* **Molecular volumes** which correspond to the space occupied by the atoms
   * **Van der Waals molecular volume** (**V<sub>vdw</sub>**) corresponding to the space delimited by the **S<sub>vdw</sub>** and containing the atoms.
   * **Probe excluded molecular volume** (**V<sub>mol-exc</sub>**) corresponding to the space delimited by the **S<sub>exc</sub>** and containing the atoms.
   * **Probe accessible molecular volume** (**V<sub>mol-acc</sub>**) corresponding to the space delimited by the **S<sub>acc</sub>** and containing the atoms. This type of volume can be defined but, to the best of our knowledge, has no interesting physical meaning and is not used. This volume is not provided by the program but can be manually calculated if desired ( **V<sub>mol-acc</sub>** = **V<sub>mol-exc</sub>** + **V<sub>probe-shell</sub>** ).
* **Void volumes** which correspond to the empty space unoccupied by atoms (the "negative" of the molecular volumes):
   * **Complete void** (**V<sub>void-total</sub>**) corresponding to the space unoccupied by atoms, delimited by the **S<sub>vdw</sub>**.
   * **Probe excluded void** (**V<sub>void-exc</sub>**) corresponding to the space not covered by the atoms nor the probes between **S<sub>vdw</sub>** and **S<sub>exc</sub>**.
   * **Probe occupied void** (**V<sub>void-occ</sub>**) corresponding to the space that can be covered by the full probe floating around atoms and delimited by **S<sub>exc</sub>**.
   * **Probe accessible void** (**V<sub>void-acc</sub>**) corresponding to the space that can be covered by the center of the probe floating around atoms and delimited by **S<sub>acc</sub>**.

<img src="https://user-images.githubusercontent.com/65511614/100401266-57e85a80-3059-11eb-9720-de23e212beae.png">

# Surfaces and volumes when using two probes
As seen in the image above, the surface and volume of isolated cavities can be easily defined but pockets that go inside molecules and are connected to the "outside" don't have a clear limit when using the rolling probe concept. To circumvent this issue, a special mode involving two probes was introduced to the program MoloVol where a second large probe is rolling around the exterior of the molecule (see [Two probes modes](https://github.com/jmaglic/MoloVol/wiki/Two-probes-mode)).
While the surface and volume types defined above remain valid for this two probe mode, some of these surfaces are divided into sub-types.
For instance, the **probe excluded molecular volume** will be divided into two sub-types: **probe<u>s</u> excluded molecular volume** and **probe <u>2</u> excluded molecular volume** (sometimes referred as the shell volume, see program <sup>3</sup>V [article](https://academic.oup.com/nar/article/38/suppl_2/W555/1106824) and [website](http://3vee.molmovdb.org/)).
The following image describes the new types of surface and volume considered in the two probe modes.

<img src="https://user-images.githubusercontent.com/65511614/100403475-4c982d80-305f-11eb-81c2-4f73f2f275d7.png">

Note that more types could be considered (e.g. probe 1 excluded molecular volume) but they were deemed useless and are therefore not described.

# Special considerations regarding isolated cavities
In some cases, it can be interesting to calculate a molecular volume or surface that is only delimited by a probe coming from the outside, i.e. considering the isolated cavities as part of the molecular volume. It is often the case for biomacromolecules such as proteins because the isolated cavities are considered useless for their activity (assuming that the cavity does not become accessible during conformational change).

The program MoloVol provides the following volume and surface area values in the report file:
* outside probe excluded surface area = **S<sub>exc-total</sub>** - **S<sub>exc-cavities</sub>** (only provided in single probe mode, not for unit cell analysis)
* outside probe accessible surface area = **S<sub>acc-total</sub>** - **S<sub>acc-cavities</sub>** (only provided in single probe mode, not for unit cell analysis)
* outside probe excluded molecular volume = **V<sub>mol-exc</sub>** + **V<sub>void-occ-cavities</sub>** (not for unit cell analysis)

The following volume has no useful physical meaning and is not provided but can be manually calculated from other values if desired:
* outside probe accessible molecular volume = **V<sub>mol-acc</sub>** + **V<sub>void-acc-cavities</sub>**

The image below illustrate what would corresponds to the **outside probe excluded molecular volume** sometimes simply referred as the **molecular volume** in biochemistry.

<img src="https://user-images.githubusercontent.com/65511614/100405473-fa0d4000-3063-11eb-85d5-2ef80cb3a46f.png" width="401" height="403">
