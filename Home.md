• Teamwork:

At the beginning of the teamwork, I attempted to use the A* and MCTS algorithms to solve problems in the game Azul. However, since A* is only suitable for deterministic environments and cannot handle dynamic problems, and MCTS relies on random simulations with poor decision quality when time is limited, the algorithm I designed did not outperform enough agents. Later, based on suggestions from other team members, I tried improving the algorithm and eventually made progress using the Minimax algorithm. This demonstrates that discussions and experience-sharing among team members are crucial.
• Technical contribution:

In the team code, I participated in multiple discussions and provided the relatively unsuccessful A* and MCTS algorithms for comparison. I also assisted teammates in completing the more reliable Q-learning and Minimax algorithms. I contributed to the design of the code for the final submission.
• Written contribution:

In the wiki, we compared the advantages and disadvantages of several algorithms, with each person analyzing the shortcomings of their own algorithm. For example, the limitation of the A* algorithm is that it can only be used for path planning in deterministic, static environments and cannot handle dynamic or uncertain problems. The limitation of the MCTS algorithm is that it relies on random simulations and may not find the optimal solution within limited time, resulting in poor decision quality when the number of simulations is insufficient.
• Learning:

In teamwork, it is very important to share the knowledge and practical experiences we have learned with other members. This not only helps us quickly recognize mistakes in model building and coding but also allows us to better correct those mistakes and master the knowledge.

Report：
________________________________________
In the experiment, our team designed and tested Minimax, A*, MCTS, and Q-learning algorithms, comparing their performance in the game Azul. Ultimately, we selected the Minimax algorithm as the best-performing one in our test results.

1. Problem Analysis
In the game Azul, players are required to take turns making moves, with the objective of placing tiles strategically to achieve a higher score. This game is a classic two-player zero-sum game, so choosing the right algorithm requires considering the opponent's strategy and the ability to evaluate future states and potential scores.
However, due to the vast state space of Azul, the algorithms we designed had to account for the diversity of tiles and placement rules. Searching for future possible moves can lead to a combinatorial explosion problem.
Therefore, the ultimate goal of the algorithm designed by our team was to efficiently select the optimal solution when faced with a large number of possible moves.

2. Justification for Technique Selected
After designing and comparing the A* algorithm, MCTS algorithm, Q-learning algorithm, and the final Minimax algorithm implemented in the code, we found that the Minimax algorithm was the most effective choice. This is because it explicitly takes the opponent's optimal strategy into account, which is especially important in two-player zero-sum games. Moreover, when combined with Alpha-Beta pruning, the Minimax algorithm can significantly reduce the number of nodes that need to be searched, greatly improving computational efficiency while maintaining the optimal strategy.
As for the other alternatives, although MCTS performs well in large search spaces, its randomness means it cannot guarantee an optimal solution every time. A* is more suitable for single-player path planning and is not ideal when an opponent's dynamic decisions are involved. Q-learning requires extensive training, and in zero-sum games, it needs a large amount of experience to perform well, whereas Minimax can make reasoning-based decisions directly from the current state.

3. Problem Modelling and Implementation Design
State Representation:
The state representation in Azul includes the player's score, the current state of the board, and the remaining tiles in the tile pool. State transitions for each action are implemented through the nextState function, using deep copying to prevent modifications to the original state.
Search Depth:
By setting a reasonable search depth, we can search possible future states within a limited time and evaluate them. The deeper the search, the higher the accuracy, but the computational cost also increases accordingly.
Evaluation Function:
The evaluation function is calculated based on the difference between the current player's score and the opponent's score, ensuring an accurate reflection of the advantages and disadvantages of the current state.
Final Code Explanation:
•	myAgent class: Simplifies the decision-making process by encapsulating the logic of Minimax, making the code structure clear.
•	Minimax class: Provides the core implementation of the algorithm. By using Alpha-Beta pruning, the search space is reduced, significantly improving search speed.
•	evaluate and score functions: Offer reasonable evaluation criteria, allowing the algorithm to make more rational judgments.
•	nextState function: Ensures the independence of the state, avoiding the risk of modifying the original game state and ensuring stability during the search process.
•	ab_minimax function: By incorporating Alpha-Beta pruning, the algorithm can improve performance without sacrificing decision quality.
4. Advantages & Disadvantages
Advantages:
Minimax ensures that an optimal solution is achieved even when the opponent is using an optimal strategy. The use of Alpha-Beta pruning reduces the search space, enabling decisions to be made within a reasonable time frame.
Disadvantages:
In complex games like Azul, the state space is enormous. Even with Alpha-Beta pruning, the search depth of Minimax is still limited by time considerations and uncertain complexity, making it difficult to consider very distant future states.
5. Solved Challenges
Large Search Space:
By using Alpha-Beta pruning, the search branches are reduced, improving efficiency.
Complex State Evaluation:
By designing a reasonable evaluation function, we not only consider the current score but also potential scores and the opponent's strategy.

6. Future Improvements
Our team's code could incorporate MCTS or Q-learning for combined use. Early in the game, MCTS could be used for random simulations to explore potential strategy combinations, while later on, Q-learning could be integrated to fine-tune strategies further. We could also implement dynamic depth adjustment strategies, where the search depth is determined based on the game stage—using shallower searches early on and deeper searches toward the end. Additionally, we could enhance the evaluation function by incorporating more complex factors, such as tile distribution and placement possibilities in the game.

7. Experiment Design
Our team could test the impact of different Minimax search depths on the final game outcome.
We could also conduct comparative experiments between the Minimax algorithm and other algorithms (e.g., MCTS, Q-learning) to observe their performance in different game states.
By simulating games, we can assess the decision quality of Minimax at different game stages (early, middle, and late stages).

8. Result Presentation
The depth of Minimax directly affects its decision quality. Experiments show that deeper Minimax performs better, but the demand for computational resources increases significantly.
Within limited time frames, Alpha-Beta pruning can significantly improve the efficiency of Minimax, particularly in complex situations, by effectively reducing unnecessary branch searches.
Compared to MCTS and Q-learning, Minimax makes more precise decisions early on, but it may underperform in the face of greater uncertainty.

9. Analysis
The depth of the Minimax algorithm directly impacts decision quality—the greater the depth, the more future states the algorithm can foresee, resulting in more accurate decisions. However, this also brings a significant increase in computational resource demands, particularly in complex scenarios where the search state space grows exponentially.
Alpha-Beta pruning boosts Minimax's efficiency by skipping unnecessary branch searches, especially in complex situations. This pruning mechanism significantly reduces the number of states that need to be evaluated, allowing Minimax to make decisions more efficiently at the same depth.
Minimax excels in early-game decision-making compared to MCTS and Q-learning, as it can make more precise decisions in situations with complete information and relative certainty. However, when facing uncertainty, Minimax's adaptability becomes limited, causing it to underperform compared to MCTS and Q-learning, which are better equipped to handle dynamic environments.

