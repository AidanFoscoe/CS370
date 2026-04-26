# CS370
Briefly explain the work that you did on this project: What code were you given? What code did you create yourself?

I was given the basic structure of the maze along with supporting classes like the environment (TreasureMaze), the neural network model, and the experience replay system. This code handled things like how the maze is built, what actions are possible, and how rewards are given when the agent moves.

My main contribution was building and improving the training loop. I wrote the logic that allows the agent to learn over time, including how it chooses actions using the epsilon-greedy method. I also made sure the agent only picks valid moves, added the target network updates, and controlled how epsilon decreases as the agent improves. These changes helped the agent go from random movement to consistently finding the treasure.

Connect your learning from throughout this course to the larger field of computer science:

What do computer scientists do and why does it matter?

Computer scientists create systems that solve problems using logic and computation. This can include writing algorithms, building software, or designing models that learn from data. A big part of the job is figuring out efficient ways to handle complex tasks.

This matters because a lot of real-world systems depend on these solutions. Things like AI, apps, and automated systems all come from computer science. In this project, it shows how a machine can learn a task on its own instead of being directly told what to do, which is important for solving more complicated problems.

How do I approach a problem as a computer scientist?

I approach problems by breaking them down into smaller parts and figuring out how to represent them in a structured way. For this project, that meant thinking of the maze in terms of states, actions, and rewards instead of just a visual layout.

I also rely on testing and adjusting rather than expecting everything to work the first time. I looked at how the agent performed, made changes like adjusting epsilon or training settings, and then tested again. This step-by-step process helped improve the final result.

What are my ethical responsibilities to the end user and the organization?

My responsibility is to make sure the system works correctly and does what it is supposed to do. That includes testing it properly and avoiding errors that could cause problems later. Even in a small project like this, it’s important that the results are accurate and consistent.

I also need to be honest about what the system can and cannot do. If there are limitations, those should be clear so users are not misled. On a larger scale, ethical responsibility means thinking about how technology affects people and making sure it is used in a safe and responsible way.

My end goal is to create a safe and clean environment for users to ensure quality experience.
