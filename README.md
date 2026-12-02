# **Tic Tac Toe**

![lint-proof](images/app-preview.png)

What I have created here is a simple tic tac toe web app using an HTML, CSS, and JavaScript tech stack. It takes in a user click input and returns a single-letter output, switching between X and O continuously until a three-in-a-row appears. After we are done playing, there is a restart button to restart the game.

# How The Problem Was Approached

Initially, the method I came up with was to assign each cell with 3 identifiers: x-coordinate, y-coordinate, and symbol. Every cell acts as its own object that determines whether it has won by looking at the 2 cells in its left, right, and diagonal. This method in theory should be able to scale near-infinitely to T x T above 3 x 3 . However, doing it poses a massive undertaking, both in terms of code complexity and computational overhead, as every object would then be calling out for each other simulatenously, increasingly so at every passing turn.

As a result, I searched up references from YouTube and other websites. The reference pool consists of 2 YouTube videos and 1 website, the links to which will be provided below.

| Source | How It Did the Task |
| :---- | :---- |
| https\://www\.geeksforgeeks.org/javascript/simple-tic-tac-toe-game-using-javascript/ | Create the boxes as the active listener Treat every boxes as actual things, disabling them when not interacted with |
| https\://youtu.be/B3pmT7Cpi24?si=\_ua-nJsiuPkf604c | Create an array as a place where the operations happen Treat X and O winning as separate cases, with explicit handling for both and removing them individually |
| https\://youtu.be/AnmwHjpEhtA?si=ifjJ82KJRnK3qrj3 | Create an array as a place where the operations happen Treat X and O universally |

Overall, the common notion leads to creating an explicit win condition where if the cells are filled with said winning conditions the game will return a status display of which side had won. Because the first two references gave a dedicated treatment to handling X and O, the methods could prove to be computationally heavier. The last one is therefore more appealing as it offers a universal approach and shorter lines of code while keeping the solutions similar.

Additionally, there was a possibility of using Tailwind CSS, but it was deliberately avoided due to keeping the overall tidiness and modularity of the code.

# Code Quality

The code quality is examined through static analysis via ESLint run on the root of the codebase, which tests the codebase against various code quality metrics and returns no flags, therefore proving the codebase to be well-optimised.  
![app-preview](images/lint-proof.png)

The code has also been confirmed to not have any dead codes nor duplicates, which maintains efficiency.
