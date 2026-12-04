# I'm Moisés Carbó Fuster



Physics & Mathematics graduate in the University of Vienna interested in software development,
scientific computing, data science and open-source projects.

Currently improving my Python and programming skills, learning Linux, and exploring about
software engineering and AI tools.



## About Me

- BSc in Physics and Mathematics
- Academic background in General Relativity, Cosmology, Differential Geometry, Numerical Mathematics and Data Science
- Programming in Python, Bash, C, and C++
- Learning Linux and system tools
- Interested in scientific computing,  machine learning, and software development



## Skills

**Languages**

- Python
- Bash
- C/C++

**Tools**

- GitHub
- Linux
- OpenCode

**Scientific Computing**

- Numerical methods
- Data analysis
- Machine learning


## Featured Projects

### blackhole_ml
Project to train a Neural Network capable to determine the parameters (mass, charge, spin, NUT) of a blackhole given the form of its shadow (the black spot an observers sees on the sky). In my Physic's Bachelor Thesis I derived and worked with the equations that describe the shadow out of the parameters, so to generate the dataset these equations are applied directly.

The project is fully written in Python and a lot of the work happens in Notebooks.

*Steps:*
- Write module that generates a shadow (plus Gaußian noise) out of the parameters
- Extend the module to generate whole datasets of shadows, each one with different parameters
- Neural Network training
- Results analysis and conclusions

*Tools:*
- Python environment handled with `uv` 
- The whole list of used packages can be found in `pyproject.toml`, but the main ones are `numpy`, `matplotlib`, `scipy`, `emcee`, `torch`
- Since I have an integrated graphics card, `torch` had to be run in the CPU (which was not too tragic due to the size of the network)
- OpenCode: AI-agents were used over all the project to help in the coding part using the SDD-workflow. The used Markdown files and the different specs can be found in `opencode` 

### cumec

Customisable metronome written in C, that has the peculiarity that one can choose manually where to put the strong beats and how long a single bit should last. This allows to make any desired rythm patters, even irregular ones, as those used in flamenco's bulerías or siguiriyas,

*Tools used:*
- C: audio is played by SDL3, and the graphical interface will be written with ncurses (until that comes a command line variant is aviable)
- To be able to manipulate the metronome's behaviour it was necessary to use pointers and multithreading

### Machine Learning in Computational Physics

This is not an own project. In my physic's degree I attended a lecture on machine learning and I have uploaded the material together with my solutions and professor's. The course goes from most basic concepts, like regression and clustering, to more advanced, as neural networks and generative models.


### tengwriptor
Python tool that is able to transcribe text into Tolkien's elvish script. It supports several writing systems and languages, and allows to choose font, styling, ... 

*Tools used:*
- Python: manly manipulation of strings and dictionaries

- LaTeX

  Since the nature of elvish script does not allow to transcribe letter by letter, a first step is done, which takes a word and adds or removes characters, so that such a transcription per position is possible and the algorithm is kept as simple as possible

## Currently Learning

- Linux system
- Modern C++
- AI programming tools
- Testing and documentation
