Revision: 0cffaa11749eb33fa33afc0d762ef3781b521026 (18.01.2015 18:15:05)
Image: j
Machine: CPU i5 one core. Theano mode - cpu/

# Using TrainFunctionSimple
Default version:
```python
pyrfactor = .7
pyrlevels = 4
of = MultiscaleOF(I0, I1, pyrlevels=pyrlevels, pyrfactor=pyrfactor, num_warps = 10,
                  train_function_args=dict(rate=0.1, num_steps = 50, alpha = 0.1,),
                  class_train_function=TrainFunctionSimple)
```

TrainFunctionSimple.get_energy. Version 1:
```python 
    def get_energy(self,):
        Edata = T.sum(T.pow(self.tIx * self.tu + self.tIy * self.tv + self.tIt, 2))
        
        Ereg1 = T.sum(self.tu*self.tu + self.tv*self.tv)
        return Edata+self.alpha*(Ereg1)   
```

TrainFunctionSimple.get_energy. Version 2:
```python 
    def get_energy(self,):
        Edata = T.sum(T.pow(self.tIx * self.tu + self.tIy * self.tv + self.tIt, 2))
        
        Ereg1 = T.sum(T.pow(self.tu, 2) + T.pow(self.tv, 2))
        return Edata+self.alpha*(Ereg1)   
```

Version 3:
alpha casted to numpy.float32

* Default: 41.5789999962 sec
* TrainFunctionSimple.get_energy. Version 1: 44.7279999256
* TrainFunctionSimple.get_energy. Version 2: 41.2400000095
* Version 3: 39.4579999447, 41.8450000286

# Using TrainFunctionTV
* default: 95.0640001297
* default with gpu enabled: 138.63499999, 144.371999979
* With T.pow instead of '**2': 99.6100001335



