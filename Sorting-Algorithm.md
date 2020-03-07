You have an unordered collection of comparable elements that you want to order in increasing or decreasing order. Literature helps with a lot of algorithms which might be used to accomplish the goal. 
Best algorithms depends on their computational complexity, expressed as a function of the number of operations required giving the number of comparable elements provided in input. The bigger this amount is, the more you have to wait till execution completes. It does not depend on your laptop performances or on your cloud computing services supplier. Even with the fastest processor never realised before it would take years when it comes to very largest instances of data to process. The way to approach a problem matters and what the right algorithm could do in a specific situation is reaching the same result with far less steps. Maybe you do not want to focus on how you have to implement those algorithms, because priority suggests you to chose them in a hurry without spending time on knowing which class to instantiate or dealing with other techincal issues. 
# Strategy pattern and Factory Pattern
So, selectable algorithms and a centralised component which manage their instantiation lead us to the adoption of two Design patterns (from GoF).
## Strategy Pattern
Interchangeably behaviour
## Factory pattern
No dependency to concrete implementation of algorithms, respecting open closed principles (the letter 'O' of SOLID principles)

Here it is a computational diagram of what has been figured out.
![](https://github.com/giovannicappabianca/Algorithms/blob/master/docs/SortingAlgorithmModel.PNG)