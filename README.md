# Python Quiz 2 Study Pack

Original study material based on the Quiz 2 topic list and the course archives provided with the request. Open the `.ipynb` files in Jupyter Notebook, JupyterLab, VS Code, or Google Colab.

## Contents

- `notebooks/01-functions.ipynb` — function definitions/calls, defaults, keyword arguments, recursion, lambdas, docstrings, tuple unpacking, `*args`, `**kwargs`, and `functools.partial`.
- `notebooks/02-object-oriented-programming.ipynb` — classes/instances, `__init__`, instance and class attributes, methods, private-attribute conventions, static methods, and class methods.
- `notebooks/03-quiz-sample-questions.ipynb` — concise recap of the provided sample questions.
- `notebooks/03-numpy-course-review.ipynb` — course Week 5 NumPy: shapes/dtypes, creation, indexing/slicing, views/copies, reductions, broadcasting, reshape, sort, flatten/ravel, and joining/splitting arrays.
- `notebooks/04-pandas-course-review.ipynb` — course Week 6 Pandas: Series/DataFrames, selection, missing data, alignment, aggregation, merge/join/concat, grouping, reshaping, time series, categoricals, and plotting notes.
- `notebooks/05-spark-and-erd-course-review.ipynb` — course Week 9 PySpark setup/CSV/DataFrames/lazy actions, plus Week 2 ERD requirements, schema checklist, and Pets/insurance scenarios.
- `notebooks/06-quiz-practice.ipynb` — 30 mixed practice questions: 12 Functions, 12 OOP, and 6 Other Topics.
- `notebooks/07-quiz-answer-key.ipynb` — worked answers and explanations. Try the practice notebook first.
- `requirements.txt` — NumPy and Pandas needed for the corresponding examples.

## Put the pack on GitHub / open in Colab

Upload the `quiz2-python-study` folder contents to your repository. In Google Colab, use **File → Open notebook → GitHub**, enter the repository URL, and choose a notebook. The PySpark lesson includes its Colab setup example.

## Suggested routine

1. Read one topic notebook and run its examples. For output questions, predict first.
2. Complete the practice quiz without opening its answer key.
3. Review missed concepts in the corresponding lesson notebook and retry from memory.
4. For PySpark, use Google Colab or another environment with PySpark/Java available; the examples are commented so ordinary Python kernels do not fail.

Install the numerical/dataframe dependencies with `pip install -r requirements.txt`. PySpark is not part of that lightweight requirements file; the course setup uses `%pip install -q pyspark` in Colab.

## Source coverage

The submitted topic list names all 10 function tutorials and all 9 OOP tutorials. Their listed concepts are covered by notebooks 01 and 02. The uploaded course archives were also inspected: Week 2 ERD review, Week 5 NumPy, Week 6 Pandas, and Week 9 PySpark. The supplemental notebooks include the topics and design criteria present in those materials.

The tutorial site could not be fetched in this environment because its hostname did not resolve. This pack follows the topic descriptions and URL list in the request; it does not claim a line-by-line comparison with live page text. The notebooks are newly written explanations/examples, not copied tutorial content.

## Linked tutorials supplied in the request

### Functions
- [Python functions](https://www.pythontutorial.net/python-basics/python-functions/)
- [Default parameters](https://www.pythontutorial.net/python-basics/python-default-parameters/)
- [Keyword arguments](https://www.pythontutorial.net/python-basics/python-keyword-arguments/)
- [Recursive functions](https://www.pythontutorial.net/python-basics/python-recursive-functions/)
- [Lambda expressions](https://www.pythontutorial.net/python-basics/python-lambda-expressions/)
- [Function docstrings](https://www.pythontutorial.net/python-basics/python-function-docstrings/)
- [Unpacking tuples](https://www.pythontutorial.net/python-basics/python-unpacking-tuple/)
- [`*args`](https://www.pythontutorial.net/python-basics/python-args/)
- [`**kwargs`](https://www.pythontutorial.net/python-basics/python-kwargs/)
- [Partial functions](https://www.pythontutorial.net/python-basics/python-partial-functions/)

### Object-oriented programming
- [OOP overview](https://www.pythontutorial.net/python-oop/python-object-oriented-programming/)
- [Classes](https://www.pythontutorial.net/python-oop/python-class/)
- [Class variables](https://www.pythontutorial.net/python-oop/python-class-variables/)
- [Methods](https://www.pythontutorial.net/python-oop/python-methods/)
- [`__init__`](https://www.pythontutorial.net/python-oop/python-__init__/)
- [Instance variables](https://www.pythontutorial.net/python-oop/python-instance-variables/)
- [Private attributes](https://www.pythontutorial.net/python-oop/python-private-attributes/)
- [Class attributes](https://www.pythontutorial.net/python-oop/python-class-attributes/)
- [Static methods](https://www.pythontutorial.net/python-oop/python-static-methods/)
