You have an unordered collection of comparable elements that you want to order in increasing or decreasing order. Literature helps with a lot of algorithms which might be used to accomplish the goal. 
Best algorithms depends on their computational complexity, expressed as a function of the number of operations required giving the number of comparable elements that provided in input. the bigger it is, the more you have to wait till execution completes. Maybe you do not want to focus on how you have to implement those algorithm, ma you want to chose them in a hurry without spending time on knowing which class to instantiate to perform this task. 
# Strategy pattern and Factory Pattern
So, selectable algorithms and a centralised component which manage their instantiation lead us to the adoption of two Design patterns (from GoF).
## Strategy Pattern
Interchangeably behaviour
## Factory pattern
no dependency to concrete implementation of algorithms, respecting open closed principles (the letter 'O' of SOLID principles)

Here it is a computational diagram of what has been figuired out.
![](https://github.com/giovannicappabianca/Algorithms/blob/master/docs/SortingAlgorithmModel.PNG)