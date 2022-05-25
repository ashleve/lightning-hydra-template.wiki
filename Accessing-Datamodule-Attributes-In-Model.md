
The simplest way is to pass datamodule attribute directly to model on initialization:

```python
# ./src/pipelines/train_pipeline.py
datamodule = hydra.utils.instantiate(config.datamodule)
model = hydra.utils.instantiate(config.model, some_param=datamodule.some_param)
```

> **Note**: Not a very robust solution, since it assumes all your datamodules have `some_param` attribute available.

Similarly, you can simply pass a datamodule config as an init parameter:

```python
# ./src/pipelines/train_pipeline.py
model = hydra.utils.instantiate(config.model, dm_conf=config.datamodule, _recursive_=False)
```

Another approach is to access datamodule in LightningModule directly through Trainer:

```python
# ./src/models/mnist_module.py
def on_train_start(self):
  self.some_param = self.trainer.datamodule.some_param
```

> **Note**: This only works after the training starts since otherwise trainer won't be yet available in LightningModule.
