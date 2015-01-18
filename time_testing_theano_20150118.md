Revision: 0cffaa11749eb33fa33afc0d762ef3781b521026 (18.01.2015 18:15:05)
Image: j
Machine: CPU i5 one core. Theano mode - cpu/

Default version:
'''python
of = MultiscaleOF(I0, I1, pyrlevels=pyrlevels, pyrfactor=pyrfactor, num_warps = 10,
                  train_function_args=dict(rate=0.1, num_steps = 50, alpha = 0.1,),
                  class_train_function=TrainFunctionSimple)
'''

Default: 41.5789999962 sec



