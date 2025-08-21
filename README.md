# Project: Visualizing the history of nobel prize winners
A collection of code and resources for visualizing the history and trends of Nobel Prize winners using data analysis techniques.

The Nobel Prize has been among the most prestigious international awards since 1901. Each year, awards are bestowed in chemistry, literature, physics, physiology or medicine, economics, and peace. In addition to the honor, prestige, and substantial prize money, the recipient also gets a gold medal with an image of Alfred Nobel (1833 - 1896), who established the prize.

![](Nobel_Prize.png)

The Nobel Foundation has made a dataset available of all prize winners from the outset of the awards from 1901 to 2023. The dataset used in this project is from the Nobel Prize API and is available in the `nobel.csv` file in the `data` folder.

In this project, you'll get a chance to explore and answer several questions related to this prizewinning data. And we encourage you then to explore further questions that you're interested in!

## Questions and Answer
What I'll be placing in the answer are just text format please refer to [notebook.ipynb](./notebook.ipynb) for the code 

**Question #1**: What is the most commonly awarded gender and birth country?

**Answer**: The top gender that received awards are **Male**. The top countries who receives nobel awards are **United States of America**.

**Question #2**: Which decade had the highest ratio of US-born Nobel Prize winners to total winners in all categories?

**Answer**: 2000

**Question #3**: Which decade and Nobel Prize category combination had the highest proportion of female laureates?

**Answer**: 2020 & Economics

**Question #4**: Who was the first woman to receive a Nobel Prize, and in what category?

**Answer**: Marie Curie in Physics category

**Question #5**: Which individuals or organizations have won more than one Nobel Prize throughout the years?

**Answer**: The individuals or organization that are repeated winners are the following:
- Comité international de la Croix Rouge (International Committee of the Red Cross)
- Linus Carl Pauling
- John Bardeen
- Frederick Sanger
- Marie Curie, née Sklodowska
- Office of the United Nations High Commissioner for Refugees

## Analysis Steps
1. Data Loading: Used the given `schools.csv` to analyze
2. Data Exploration: Look into the data and take advantage of what it gives
3. Data Processing: Use python, pandas, and numpy to filter the data to produce an answer to the question provided.

## Libraries used
* Python
* Pandas
* Numpy

## How to run
1. Clone this repo through https or ssh.
2. Run this on virtual env `you don't want your local python setup to be messy ;)`
3. Run this command
```
pip install -r requirements
```
4. Open it through Jupyter Notebook, VS Code, or any text editor that you use.

## License
This project is licensed under the MIT License - see the LICENSE.md file for details

## Acknowledgement
* **Datacamp's** Associate Data Science in Python
* **Datalab** - I only placed it here because I used only the free versioon which limits me to 3 workbooks only
