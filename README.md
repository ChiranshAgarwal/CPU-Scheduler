# CPU Scheduler

**Author:** Chiransh Agarwal

## Project Description
Operating systems play a crucial role in managing computer resources efficiently. This project is a desktop application that simulates and visualizes various CPU scheduling algorithms. It allows users to input process data and view performance metrics (Waiting Time, Turnaround Time, Completion Time) to understand how different scheduling strategies affect resource utilization.

### Supported Algorithms
1.  **First-Come, First-Served (FCFS)**
2.  **Shortest Job First (SJF)** [Non-preemptive]
3.  **Shortest Remaining Time First (SRTF)** [Preemptive]
4.  **Round Robin (RR)**
5.  **Priority Scheduling**
6.  **Multilevel Queue Scheduling**
7.  **Smart Scheduling** (Dynamically selects the best algorithm based on process characteristics)

## Technologies Used
* **Electron:** Frontend framework for a responsive, cross-platform user interface.
* **C++:** Backend logic for high-performance execution of scheduling algorithms.
* **IPC (Inter-Process Communication):** Bridges the Electron UI and C++ backend for real-time data exchange.

## Installation

**Prerequisites:** Ensure you have a C++ compiler (C++11 or higher) and Node.js installed.

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/ChiranshAgarwal/CPU-Scheduler.git](https://github.com/ChiranshAgarwal/CPU-Scheduler.git)
    cd CPU-Scheduler
    ```

2.  **Compile the Backend**
    ```bash
    g++ -o scheduler.exe scheduler.cpp
    ```

3.  **Install Dependencies & Run**
    ```bash
    npm install
    npm start
    ```

## How to Use

1.  **Select Algorithm:** Choose one of the 7 algorithms from the dropdown menu (e.g., Round Robin, Smart Scheduling).
2.  **Input Process Data:** Enter the following parameters separated by spaces:
    * **Process IDs:** (e.g., `1 2 3 4`)
    * **Burst Times:** (e.g., `5 8 2 4` — cannot be zero)
    * **Arrival Times:** (e.g., `0 1 2 3`)
    * **Priority:** (Required for Priority/Smart scheduling)
    * **Time Quantum:** (Required for Round Robin)
3.  **Run:** Click the **"Run Scheduler"** button.
4.  **Analyze:** The application will display a table with Completion Time, Turnaround Time, and Waiting Time, along with system averages.

## Smart Scheduling
The **Smart Scheduling** feature analyzes input parameters to automatically select the most efficient algorithm:
* **High Priority Variance:** Switches to *Multilevel Queue Scheduling*.
* **Tight Arrival Times:** Switches to *SRTF*.
* **Wide Arrival Range:** Switches to *Round Robin*.
* **Default:** Uses *FCFS* if other conditions are not met.

This ensures minimized Average Waiting Time and maximized CPU usage without manual selection.

## Algorithm Overview

* **FCFS:** Processes are executed in the exact order of arrival.
* **SJF:** Selects the process with the smallest burst time (non-preemptive).
* **SRTF:** The preemptive version of SJF; switches if a new process has a shorter remaining time.
* **Round Robin:** Allocates a fixed time quantum per process in a cyclic order.
* **Priority Scheduling:** Executes processes based on assigned priority values (lower value = higher priority).
* **Multilevel Queue:** Separates processes into foreground (interactive) and background (batch) queues with different scheduling strategies.

## References
* **Algorithms:** [Neso Academy - OS Scheduling](https://youtube.com/playlist?list=PLBlnK6fEyqRitWSE_AyyySWfhRgyA-rHk&si=Kn5pgYnNhNxBF0DG)
* **Framework:** [Electron Documentation](https://www.electronjs.org/docs/latest/)
* **Logic Implementation:** [GeeksforGeeks](https://www.geeksforgeeks.org/cpu-scheduling-in-operating-systems/)