# March Madness System Design
Authors: Anna Nguyen, Katie Mendel, Andrew Heroux, Nathan Drees, Mia Li
## I. Overview
The purpose of this project is to design a system of ranking teams based on the Massey Method. It will read information from a csv file from regular season games to construct and solve a system of equations. The results will be used to provide a plausible comparison for every team, even if they have not played one another.

## III. Goals and Non-goals
### Goals
* Rank college basketball teams using the outcomes from past games.
* Provide meaningful comparisons even between teams that have not played each other.
* Read information from csv files.

### Non-goals
* Create a system that can predict scores for any two teams that play against each other.
* Take into consideration information not included in the csv file.

## IV. Milestones
1. Start date

2. Design decisions complete

3. Prototypes

4. Design documents prepared

5. Final implementation

6. Delivery

## V. Solution
a. Class diagram in Lucid Chart: in repo
![](https://github.com/404NameNotFound404/MarchMadness/blob/main/misc/Screen%20Shot%202020-10-13%20at%2012.50.48%20PM.png)
b. Description
+ Read game information from csv file
+ Construct matrices based on Massey Method
+ Set up system of equations using NumPy
+ Solve system of equations
+ Print out team rankings
 
## VI. Alternative Solutions 
a. Choice to use Python over Java
+ When I am working on the project, I want to use a language that has been proven to perform well with linear algebra, so that the program I produce can be both correct and efficient 
+ When I am applying for jobs, I want to be able to demonstrate projects in multiple different languages so I can be a more competitive candidate 
+ When I am applying for jobs, I want to be able to say that I have experience working in many different IDEs so I can be a more competitive candidate   

b. Choice to use NumPy
+ When I run into problems with using the library, I want to be able to have access to lots of community help forums and documentation so that I can resolve my issues quickly 
+ When I am working on the project, I want to use a library that has been proven to perform well with linear algebra, so that I can be confident in the solutions that it provides 
+ When I run into problems, I want to be able to have a teammate who has used the library before so that I can ask them questions if I cannot resolve the issues with suggestions from online 
+ When I am doing matrix multiplication, I want an easy to use function that is intuitive so that team members who do not understand the math behind Massey fully can still participate in writing the code 
+ When I am doing the March Madness project, I only want to have to use one library so that the code is less dependent on external third parties 

## VIII. Open Questions
* Should we take into consideration the home field advantage of a team? 
* Should we weight games later in the season as more important?
* How can we evaluate the success of our ranking scheme?
* How will test-driven development impact the quality of our final product?
* Will using python result in a slower pace of work because we are unfamiliar?

## IX. Detailed Scoping and Timeline
* Start date – October 8th, 2020 
    * Read and understand Massey Method white paper
* Design decisions - October 12th, 2020
    * Job stories on IDE, language and tools
* Prototypes - October 13th, 2020
    * Create data collection and processing script
    * Create Massey Method script for example in white paper
* Design documents - October 14th, 2020
    * Create wiki page
    * Create class diagram
    * Complete design document
* Final implementation - October 19th, 2020
    * Create tests for methods in class diagram
    * Implement the class diagram
    * Verify that tests are complete
    * Update documentation throughout development using Docstrings
* Delivery - October 22nd, 2020
    * Prepare and practice presentation
