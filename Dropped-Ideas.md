# Dropped Ideas

- - -

Hall of Shame

---

## Rendering the Neural Implicits

Creating a visual representation of the result is a nice feature, but during prolonged research this approach has been deemed unfeasible. Existing libraries cannot be easily modified to render a custom datatype and writing a custom raymarcher in python is generally considered a bad idea.
> "P.S. Please don’t build a raymarcher in Python. It’s unnecessarily difficult and terribly inefficient" - [Ahsen Khan](https://studentsxstudents.com/learning-python-by-building-a-custom-3d-renderer-2c75b21361d0)

Since none of the teammembers felt confident in creating a render pipeline for neural implicits, the feature was dropped for this project and replaced by a more extensive error analysis. 

## Custom SDFs

In the early stages of the project, an attempt was made in adding a feature for converting a custom mesh into an SDF for further use in the project. This attempt was based on a library by marian42 called [mesh-to-sdf](https://github.com/marian42/mesh_to_sdf). After trying to get it to run and repeated compatibility errors, this feature was delayed and finally dropped completely. 

Currently the program only accepts SDFs directly and will need to be slightly adapted in both dataset generation and error evaluation to read the correct distances, if the sdf is not part of the [SDFRay](https://github.com/BenLand100/sdfray) library. 