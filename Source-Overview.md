`entry.cc` contains the `main` function. From there, everything should be really easy to find, but here’s a quick rundown:
* CLI arguments are processed into options, and if they’re invalid, an explanation is provided and the program exits with `EXIT_FAILURE`.
* Options are passed to `eng::main`, and the window is set up.
* Event polling and fixed timestep updates (`eng::update`) and rendering (`eng::render`) are done repeatedly.