# Intern Housing Matchmaker

**BTE 320 Final Project: Alex Spiridellis and Elliot Tieu**

Our program helps a college student with a summer internship in New York City find a roommate and a place to live. It asks about your sleep schedule, cleanliness, social life, budget, and internship weeks. It then compares you to a group of other NYC interns and picks your best roommate. Finally, it uses recursion to chain together sublets that cover your whole summer within your budget. It ends with one recommendation: who to room with, which places to book, and what your share will cost.

## How to run it
1. Open `BTE320_Final_Project.ipynb` and click **Open in Colab**.
2. Choose **Runtime → Run all**.
3. Answer the questions in the box under the first cell.

To try new answers, choose **Run all** again.

## What's inside
- **Cell 1:** the intern and listing data (pandas) and your answers (`input()`, with `try/except` for bad input)
- **Cell 2:** the `RoommateMatcher` class, which scores and ranks roommates and uses recursion in `find_housing()` to chain sublets
- **Cell 3:** prints the final recommendation

All data is made up for the project.
