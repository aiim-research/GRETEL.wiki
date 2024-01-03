# Extending the Generator
## Quick Stuff
Creating your own dataset, in this case, means extending the [Generator](https://github.com/aiim-research/GRETEL/blob/main/src/dataset/generators/base.py) and overriding at least the following abstract methods:
```python  
    @abstractmethod
    def init(self):  
        pass
    
    @abstractmethod
    def generate_dataset(self):
        pass
```

Note that it is also highly recommended to override the **check_configuration** method defined by [Configurable](https://github.com/aiim-research/GRETEL/blob/main/src/core/configurable.py) abstract class:
```python
    def check_configuration(self):
        pass
```
## More detailed explanation
The order in which the methods are automatically called is the following:
1. *check_configuration*
2. *init*

Meanwhile, the ***generate_dataset***, which is expected to do the *"hard"* job of loading or generating the dataset in memory, is not automatically called.

NOTE: It is expected that once the ***init*** is finished, the dataset is consistent and ready to be stored by the caching mechanism. 
Thus, it is expected to find a call to the *generate_dataset* at the end of the *init* method as follows:
```python
    def init(self):
        self.my_parameter_0 = self.local_config['parameters']['my_parameter_0']
        .
        .
        .
        self.my_parameter_j = self.local_config['parameters']['my_parameter_j']

        self.generate_dataset()
```

