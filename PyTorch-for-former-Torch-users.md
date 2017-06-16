Torch中，前向传播是为了获得一张计算图；反向传播通过此计算图自动计算。

把Tensors封装成Variable变量。一个Variable变量代表一个计算图中的一个节点。
We wrap our PyTorch Tensors in Variable objects; a Variable represents a node in a computational graph.

若X是一个Variable，x.data是一个Tensor，x.grad是另外一个Variable，带有x的梯度及相关的缩放因子
If x is a Variable then x.data is a Tensor, and x.grad is another Variable holding the gradient of x with respect to some scalar value.

Tensor和Variable变量的API接口几乎一样。不同的是，使用Variables定义一个计算图，允许你自动计算梯度。
PyTorch Variables have the same API as PyTorch Tensors: (almost) any operation that you can perform on a Tensor also works on Variables; the difference is that using Variables defines a computational graph, allowing you to automatically compute gradients



