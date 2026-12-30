# Python Essentials — Jupyter Notebook Project

## Run
1. Extract the ZIP and open PowerShell in this project folder.
2. Install dependencies: `python -m pip install -r requirements.txt`
3. If needed, install Jupyter: `python -m pip install notebook`
4. Start it: `python -m notebook`
5. Open `Python_Essentials_Files_APIs_JSON.ipynb`, select Python 3, then choose **Run → Run All Cells**.

## Structure
- `Python_Essentials_Files_APIs_JSON.ipynb` — complete notebook practical
- `data/students.csv` — five student records
- `data/supplementary.json` — offline fallback data
- `output/student_results.json` — generated output (sample fallback-backed result)
- `requirements.txt` — requests dependency

## Expected calculations
| ID | Name | Total | Average | Grade |
|---:|---|---:|---:|:---:|
| 1 | Manoj | 253 | 84.33 | A |
| 2 | Rahul | 215 | 71.67 | B |
| 3 | Anjali | 283 | 94.33 | A+ |
| 4 | Kiran | 173 | 57.67 | D |
| 5 | Priya | 253 | 84.33 | A |

The notebook requests `https://jsonplaceholder.typicode.com/users`. If the request fails, it loads `data/supplementary.json`.
