# QCheckerReplication

Make sure you have Python 3.7 and git >= 1.9.

Clone the repository:
git clone https://github.com/Z-726/Bugs4Q-Framework.git

Create a Python 3.7 virtual environment:
python3.7 -m venv venv
source venv/bin/activate  

Install Qiskit:
pip install "qiskit==0.20.1"

Run buggy file:
python3 main.py run -r qiskit -b 1 -v buggy

Run on bugs4q dataset and analyze results using the code provided in resultsAnalysis.
