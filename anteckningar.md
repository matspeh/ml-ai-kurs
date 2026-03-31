# Från Patrik
Python, JupyterLab, samt gärna .git.
# Installation 
1.	Skapade konto matspeh på gitHub, sedan repot ml-ai-kurs
    1. https://github.com/matspeh/ml-ai-kurs
2.	Installerade git på dator
    1. Repo lokalt: C:\Users\MatsPehrson\mats-git-repos\ml-ai-kurs
3.	Installerade Anaconda
4.	Installerae JupyterLab
5.	–
6.	Öppna Anaconda Prompt
7.	conda create --name ml-ai-kurs python=3.11
8.	conda install pandas numpy scikit-learn matplotlib jupyterlab ipykernel
9.	python -m ipykernel install --user --name ml-ai-kurs --display-name "Python (ml-ai-kurs)"
10.	–

# Köra – vid varje körning gör detta
1.	Öppna Anaconda Prompt
    1. cd C:\Users\MatsPehrson\mats-git-repos\ml-ai-kurs
    2. conda activate ml-ai-kurs
    3. jupyter lab #starts och körs i webbläsaren
i.	Välj alternativet ”Python (ml-ai-kurs)”
2.	Avsluta genom
    1. Kernel | Restart kernel and clear output of all cells
    2. Testkör så att det fungerar, spara
    3. git add, commit och push

