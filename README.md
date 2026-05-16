# List Searching and Sorting Utility (C)

This project serves as a practical implementation of classic algorithms used to manipulate integer lists. It provides a menu-driven environment to experiment with data randomization, sorting, and searching.

## 🧠 Algorithms Implemented

* **Selection Sort:** A comparison-based sorting algorithm that divides the input list into a sorted and an unsorted sublist, repeatedly finding the minimum element from the unsorted part and moving it to the sorted part.
* **Linear Search:** A sequential search algorithm that starts at one end of a list and checks every element until the desired value is found or the list ends.

## 🚀 Features

* **Random Data Generation:** Fills an array with 10 random integers between 1 and 100.
* **Interactive Menu:** A user-friendly `switch-case` dispatch system to control program flow.
* **Stateful List Management:** The program maintains the state of the list in memory, allowing you to randomize it, sort it, and then search it.
* **Index Reporting:** When an item is found, the program returns its exact array index.

## 🛠️ Technical Overview

* **Global Scope:** Utilizes a global array `intList` and `listLength` for consistent access across functions.
* **Modular Design:** Features specific functions for each task: `randomize()`, `selectionSort()`, `linearSearch()`, and `print()`.
* **Randomization:** Seeds the generator with `time(NULL)` to ensure different results on every execution.

## 📋 How to Run

1.  **Compile the code:**
    ```bash
    gcc searching.c -o search_tool
    ```
2.  **Run the executable:**
    ```bash
    ./search_tool
    ```

## 🕹️ Menu Options

1.  **Initialise:** Always run this first to populate the list with random numbers.
2.  **Sort:** Organizes the random numbers into ascending order.
3.  **Find:** Searches for a specific number and tells you where it is located.
4.  **Print:** Displays the current state of your list.

## 📜 License
This project is open-source and free to use for educational purposes.
