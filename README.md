# RAG Pipeline with Hybrid Search

This is a standalone Python edition. All support modules for this project are included. Clone this repository or download it using GitHub’s Code menu. All source files and folders are tracked directly in the repository.

## Start on your laptop

Use Python 3.11 or 3.12. On Windows double-click `Start_Windows.bat` or run `py -3.12 start.py`. On macOS or Linux run `python3 start.py` in this folder. The first run requires internet to install dependencies. The browser opens at [localhost](http://127.0.0.1:8000). Stop with Ctrl+C.

Search for the abstract deadline and open the citation. To index your own text documents, add them to runtime/documents and click Rebuild index.

The local demo works without provider credentials. Keep this single-user project on localhost. Use only permitted documents. Any campus policies and dates are fictional. Only use public queries with an online source.

## Learn and test

See the [project notes](rag/README.md) for the architecture and examples. From the repository folder with the virtual environment activated, run the following.

```bash
python -m unittest discover -v
python -m rag.evaluate
```

The evaluation writes new measurements to `results/`. On Windows you can also use `.venv\Scripts\python.exe` in place of `python`. On macOS and Linux the corresponding path is `.venv/bin/python`.

## Project scope

This is an AI-assisted educational lab. The bundled default providers are simulated, not live model APIs. Results are example lab measurements, not production service benchmarks. See the test suite and project notes for details.
