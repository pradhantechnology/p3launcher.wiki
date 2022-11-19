Welcome to the p3launcher wiki! (**WIP - this might change often**)

# Confession
Im re-inventing wheel!
although rez is an open source package i will refrain from copying the codes and algorithms from it directly. I just want to borrow the concept of re using packages to configure environments. Then i will try build based on that concept. One of the most important purpose of this exercise is to experience the process of failing and learning.

You may have been in following situation aswell: you learn something, you think you can make it better or simpler or easier or faster, you try it, you give your best, you encounter problems, you try to solve those problems, then you solve it, then you realize, oh thats why its like that.

this has happened to me couple of times. some may think this is such a waste of time. but even though i didnt improve anything, i felt like i got to relive the experience of the original developer, and it brought me closer to understanding the concept and structure of that software.


***


# Concept
p3launcher is inspired by [rez](https://github.com/AcademySoftwareFoundation/rez/wiki). It aspires to give similar environment configuration and application launching feature. p3launcher will dynamically configure environment from the local library of installed p3launcher packages.

## what is p3launcher package?
Any folder containing p3launchPkg.py file is a p3launcher package. p3launcher will be able to find these packages in the P3LAUNCHPKGPATHS. 

### p3launchPkg.py
p3launchPkg.py is the package configuration file. It will consists of variables such as version, requirements and a pre and post command function.
1. version: semantic version of this package ([More Info](https://semver.org/))
2. requirements: list of other packages necessary to be included in the environment to use this package.
3. preCommand: runs before adding package to the env (could be useful to)
4. postCommand: runs after adding package to the env

1. all python pakcages are stored in the 
2. launch application