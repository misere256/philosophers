# 🍴​ Philosophers

![42_philosophers](https://github.com/user-attachments/assets/01f2a442-d021-4255-a586-db52b6af449f)

## Presentation
Philosophers is a project by 42 School, whose goal is to implement a simulation inspired by the philosophers problem, using threads and synchronization mechanisms.
It focuses on concurrent management of lightweight processes, the use of mutexes to avoid race conditions, and mastery of issues related to parallelism.

## Usage
```
make
# compiles the executable 'philo'

./philo 5 800 200 200 7
# launches the simulation with 5 philosophers,
# a death time of 800 ms,
# a meal time of 200 ms,
# a sleep time of 200 ms,
# a stop condition after 7 meals per philosopher
```
