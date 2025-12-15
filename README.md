\# 🚀 HPC Parallel Word Frequency Counter



A high-performance C application that calculates word frequency in large text datasets using \*\*OpenMP\*\*. This project demonstrates the power of \*\*Parallel Computing\*\* by comparing a Serial implementation against a Parallel Multi-threaded implementation.



!\[Project Status](https://img.shields.io/badge/Status-Completed-success)

!\[Language](https://img.shields.io/badge/Language-C-blue)

!\[Tech](https://img.shields.io/badge/Technology-OpenMP-green)



\## 📌 Project Overview

The goal of this project is to optimize the classic \*\*Word Count Problem\*\* using high-performance computing techniques. By utilizing \*\*OpenMP\*\*, the application distributes the workload across multiple CPU threads, significantly reducing execution time for large datasets compared to a single-threaded approach.



\## ✨ Key Features

\* \*\*Parallel Processing:\*\* Utilizes `omp parallel for` to process data chunks concurrently.

\* \*\*Optimized Data Structure:\*\* Implements a custom \*\*Hash Table\*\* with Chaining for $O(1)$ average insertion time.

\* \*\*Race Condition Handling:\*\* Uses a \*\*Local-Merge Strategy\*\* (Private Tables per thread) to minimize synchronization overhead and avoid extensive locking.

\* \*\*Thread Safety:\*\* Implements `#pragma omp critical` only during the final reduction phase to ensure data integrity.



\## 📂 Project Structure

```text

HPC-Word-Count/

├── main.c                   # Source code (Serial \& Parallel logic)

├── wordcount\_sample\_2MB.txt # Dataset for testing

└── README.md                # Project documentation

⚙️ How It Works (The Algorithm)To achieve maximum speedup and avoid "False Sharing" or "Race Conditions", I implemented the Map-Reduce pattern:Map Phase (Parallel):The text is split into tokens.Each thread initializes its own Private Hash Table.Threads count words independently in their private tables (No locking needed here).Reduce Phase (Critical):After all threads finish counting, they enter a Critical Section.Each private table is merged into the Global Master Table.This minimizes the time threads spend waiting for locks.📊 Performance \& ResultsThe project includes a validation step to ensure the parallel output matches the serial output 100%.MetricDescriptionResultSpeedup$T\_{serial} / T\_{parallel}$Variable (depends on dataset size)CorrectnessValidation CheckOK (100% Match)Execution Screenshot🛠️ How to RunClone the repository:Bashgit clone \[https://github.com/SeifEldinMohamed/HPC-Parallel-Word-Count.git](https://github.com/SeifEldinMohamed/HPC-Parallel-Word-Count.git)

Open in Visual Studio:Create a new project or open the folder.Enable OpenMP:Go to Project Properties -> C/C++ -> Language.Set Open MP Support to Yes (/openmp).Run:Ensure wordcount\_sample\_2MB.txt is in the project directory.Build and Run (Ctrl + F5).👨‍💻 AuthorSeif El-Din MohamedBackend Developer | .NET | HPC Enthusiast

\*\*مبروك عليك يا هندسة، كدة أنت جاهز 100%!\*\* 🚀

