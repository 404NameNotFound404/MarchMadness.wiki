### Requirements
- As a user, I want the ranking system to take into account home team advantage, so that the ranking system can provide more insight into how teams perform.

- As a user, I want to be able to view whichever ranking I choose, so that I can view the rankings and decide which one to use for myself.

- As a developer, I want to be able to implement the alternative ranking system with minimal repeated code, so that I can maintain DRY code.

### Analysis
- Epic: As a developer, I want to give my users options, so that I can delight them with a product that meets and exceeds their expectations.
    - Story: As a user, I want the ranking system to take into account home team advantage, so that the ranking system can provide more insight into how teams perform.
        - Task: Research home field advantage to see if it something worth pursuing
        - Task: Create a multiplier for when home team loses
        - Task: Create prototypes for different possibilities
    - Story:  As a developer, I want to be able to implement the alternative ranking system with minimal repeated code, so that I can maintain DRY code.
        - Task: Add a parameter to DataCollection.py to determine whether to take into consideration home team advantage
        - Task: Add if statements to read_file() method in DataCollection.py
        - Task: Add tests for additional cases in testDataCollection.py

### Design
- Home team loss results in multiplier of 1.2 for differential for both teams

- Add parameter to DataCollection.py read file function

- Add tests to testDataCollection.py