# Extending the Generator
## Quick Stuff
Creating your own dataset, in this case, means extending the [Generator](https://github.com/aiim-research/GRETEL/blob/main/src/dataset/generators/base.py) and overriding at least the following abstract methods:
```python
    @abstractmethod
    def get_num_instances(self):
        pass
    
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