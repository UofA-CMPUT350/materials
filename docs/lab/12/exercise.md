# Lab 12 Exercise Problems

Author: Nathan Sturtevant

> [!IMPORTANT]
> <RepoCard repo="UofA-CMPUT350/lab-12-exercise"></RepoCard>
> Click `Use this template` button (NOT `fork`) to create your repo based on it

> [!WARNING]
> Do not modify the provided `debug` preset in `CMakePresets.json`,
> as it may cause CI (GitHub Actions) failure.
> Add your own preset instead if you don't want to use the provided one.

> [!TIP]
> Use `cmake --preset release` for higher FPS.

## Problems

3D ray tracing has been a foundational CGI technique for generating 3D graphics in film and animation, although there
are many other alternatives. The primary operation in ray tracing is to trace a single pixel from the camera/screen into
the 3D scene to see what objects and, ultimately, what light sources it hits, which determine the final pixel colour on
the screen.

In this lab exercise, you will build a 2D ray tracer using circles in a BVH. The starter code provided places all
circles in a BVH and then tests each pixel to see if it hits a circle and sets the pixel if the test returns true.

1. The code currently draws the bounding box of all objects in the BVH. Change the code to only draw non-leaf nodes so
   the BVH structure can be seen more clearly.
2. Antialiasing: Instead of sampling a single pixel, change the code to sample four pixels (each at an offset
   of $\pm 0.3333$) and take the average to get the color of each pixel in the image. Verify that the new circles draw
   more smoothly.
3. Modify the `Scene` struct to also take a 2D vector for each circle indicating its direction of movement. Write an
   `update` function inside `Scene` that updates the location of each circle according to its movement. Then, in each
   frame, call `update` on the scene and `fullRefit` on the BVH to maintain the bounding boxes. What happens to your
   bounding boxes when this happens? (Answer this in `written.txt`)
4. Write a new `reset` function inside the BVH tree that rebuilds the tree instead of updating it. Change your loop to
   reset the BVH instead of updating the bounding boxes. What happens when you make this change? (Answer this in
   `written.txt`)
5. Some circles are drawn with their sides cut off. Why does this happen? (Answer this in `written.txt`)

### Bonus

1. Change the code to store the height inside each BVH node and draw the color of the bounding box of that BVH node
   according to its height in the tree.
2. Fix the circles so they are drawn properly.
