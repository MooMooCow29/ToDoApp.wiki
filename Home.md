### **TodoApp Wiki**

---

## Table of Contents

1. [[Overview](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#overview)](#overview)
2. [[Features](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#features)](#features)
3. [[Installation](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#installation)](#installation)
4. [[Usage](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#usage)](#usage)
    - [[Add Task](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#add-task)](#add-task)
    - [[Mark Task as Completed](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#mark-task-as-completed)](#mark-task-as-completed)
    - [[Search Tasks](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#search-tasks)](#search-tasks)
    - [[Sort Tasks](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#sort-tasks)](#sort-tasks)
    - [[Backup and Restore](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#backup-and-restore)](#backup-and-restore)
5. [[Task Structure](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#task-structure)](#task-structure)
6. [[How to Contribute](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#how-to-contribute)](#how-to-contribute)
7. [[License](https://chatgpt.com/c/67c4006a-aad4-8012-ad81-3fbd56cf030b#license)](#license)

---

## Overview

**TodoApp** is a simple C++ application designed for managing tasks in your daily life. It offers a variety of features like adding tasks with descriptions, priorities, due dates, and tags. You can also mark tasks as completed, search tasks, back them up to a file, and more.

---

## Features

- **Add Tasks**: Add tasks with a description, due date, priority, tags, and recurrence (Daily, Weekly, Monthly).
- **Mark Tasks as Completed**: Tasks can be marked as completed and the completion date is automatically recorded.
- **Sort Tasks**: Sort tasks by priority (Low, Medium, High).
- **Search Tasks**: Search through tasks by entering a description or keyword.
- **Task Recurrence**: Set tasks to recur on a daily, weekly, or monthly basis.
- **Tags**: Categorize tasks using tags (e.g., `Work`, `Urgent`).
- **Backup and Restore**: Back up your task data to a file and restore it when needed.
- **Task Progress**: Track task progress (e.g., completed tasks).

---

## Installation

To set up **TodoApp** on your local machine, follow the steps below:

### Requirements:
- A C++ compiler (like **g++**).
- A terminal/command prompt.

### Steps:

1. **Clone the repository**:
   Open a terminal or command prompt and run:
   ```bash
   git clone https://github.com/<your-username>/TodoApp.git
   ```
   
2. **Navigate to the project directory**:
   ```bash
   cd TodoApp
   ```

3. **Compile the application**:
   For Linux/macOS, use:
   ```bash
   g++ -o TodoApp main.cpp
   ```

   For Windows, you might use a different compiler (e.g., MinGW or Visual Studio). The output will be an executable file called `TodoApp`.

4. **Run the application**:
   After compilation, run the application:
   ```bash
   ./TodoApp  # For Linux/macOS
   TodoApp.exe  # For Windows
   ```

---

## Usage

### Add Task

To add a new task:
1. Select **Option 1: Add Task** from the main menu.
2. Enter the task description.
3. Set the priority (Low, Medium, High).
4. Choose a due date for the task.
5. Add tags to categorize the task (e.g., `Work`, `Urgent`).
6. Choose if the task should recur (Daily, Weekly, or Monthly).

### Mark Task as Completed

To mark a task as completed:
1. Select **Option 3: Mark Task as Completed** from the main menu.
2. Select a task from the list of tasks to mark as completed.
3. The task completion date will be recorded.

### Search Tasks

To search for tasks:
1. Select **Option 6: Search Tasks** from the main menu.
2. Enter a keyword or description you want to search for.
3. The app will display tasks that match the search query.

### Sort Tasks

To sort tasks:
1. Select **Option 5: Sort Tasks** from the main menu.
2. Choose to sort tasks by priority (Low, Medium, High).
3. The app will display the tasks in sorted order.

### Backup and Restore

To back up tasks:
1. Select **Option 7: Backup Data**.
2. The tasks will be saved to a file named `backup.txt`.

To restore tasks:
1. Select **Option 8: Restore Data**.
2. The app will load tasks from the `backup.txt` file.

---

## Task Structure

A task in **TodoApp** contains the following attributes:
- **Description**: The name or description of the task.
- **Priority**: The priority of the task (Low, Medium, High).
- **Due Date**: The date by which the task should be completed.
- **Tags**: Categories for the task (e.g., `Work`, `Urgent`).
- **Recurrence**: The recurrence of the task (Daily, Weekly, Monthly).
- **Completion Status**: Whether the task is completed or not.
- **Completion Date**: The date the task was marked as completed.

---

## How to Contribute

1. **Fork the repository** and create your branch (`git checkout -b feature/your-feature`).
2. **Make your changes** and commit them (`git commit -am 'Add new feature'`).
3. **Push to your forked repository** (`git push origin feature/your-feature`).
4. **Submit a pull request** to merge your changes into the main repository.

Feel free to contribute by reporting bugs, suggesting new features, or helping with documentation!

---

## License

This project is licensed under the MIT License - see the [[LICENSE](https://chatgpt.com/c/LICENSE)](LICENSE) file for details.

---
