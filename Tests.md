Template comes with example tests implemented with `pytest` library.

```bash
# run all tests
pytest

# run tests from specific file
pytest tests/test_train.py

# run all tests except the ones marked as slow
pytest -k "not slow"
```

To speed up the development, you can once in a while execute tests that run a couple of quick experiments, like training 1 epoch on 25% of data, executing single train/val/test step, etc. You can easily modify the tests for your use case. 

If 1 epoch is too much then make it run for a couple of batches instead (by using the right trainer flags).
