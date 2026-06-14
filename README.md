# Simple Interest Calculator - IBM Coursera Final Project

[![IBM Coursera](https://img.shields.io/badge/IBM-Coursera-1261A6?style=for-the-badge)](https://www.coursera.org/)
[![Git](https://img.shields.io/badge/Version_Control-Git-F05032?style=for-the-badge\&logo=git\&logoColor=white)](https://git-scm.com/)
[![GitHub](https://img.shields.io/badge/Repository-GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)](https://github.com/)
[![Bash](https://img.shields.io/badge/Script-Bash-4EAA25?style=for-the-badge\&logo=gnubash\&logoColor=white)](https://www.gnu.org/software/bash/)
[![Shell Script](https://img.shields.io/badge/Automation-Shell_Script-111827?style=for-the-badge)](https://www.shellscript.sh/)
[![License](https://img.shields.io/badge/License-Restricted-red?style=for-the-badge)](LICENSE.txt)

This is a Simple Interest Calculator project developed exclusively for academic purposes as part of the IBM Introduction to Git and GitHub course on Coursera.

The project demonstrates basic Git and GitHub workflow concepts through a small Bash script that calculates simple interest based on the principal amount, annual interest rate, and time period in years.

## Author

**Leonardo Martins**

[Website](https://www.leonardomartins.dev/)
[LinkedIn](https://www.linkedin.com/in/leonardomartinscunha/)
[GitHub](https://github.com/le0nardomartins)

## Project Overview

The Simple Interest Calculator is a basic command-line script created as part of an IBM Coursera project focused on Git, GitHub, repository management, open-source collaboration practices, and documentation.

The script receives three user inputs:

* Principal amount
* Annual rate of interest
* Time period in years

Then it calculates the simple interest using the formula:

```text
simple interest = principal * time * rate / 100
```

## Project Structure

```text
.
├── simple-interest.sh       # Bash script that calculates simple interest
├── README.md                # Project documentation
├── LICENSE.txt              # Restricted academic license
├── CONTRIBUTING.md          # Contribution guidelines
└── CODE_OF_CONDUCT.md       # Contributor Covenant code of conduct
```

## Getting Started

Follow these steps to run the project locally.

## Prerequisites

You need Git installed to clone the repository.

A Bash-compatible terminal is required to run the script.

Recommended environments:

* Linux terminal
* macOS terminal
* Git Bash on Windows
* WSL on Windows

## Installation

Clone the repository or download the ZIP:

```bash
git clone https://github.com/le0nardomartins/GitAndGithubProject-IBM-Coursera.git
```

Navigate to the project folder:

```bash
cd GitAndGithubProject-IBM-Coursera
```

## Running the Project

Give execution permission to the script:

```bash
chmod +x simple-interest.sh
```

Run the script:

```bash
./simple-interest.sh
```

The script will ask for:

```text
Enter the principal:
Enter rate of interest per year:
Enter time period in years:
```

After entering the values, it will display the calculated simple interest.

## Example Usage

```text
Enter the principal:
1000
Enter rate of interest per year:
5
Enter time period in years:
2
The simple interest is:
100
```

## Formula Used

```text
Simple Interest = Principal × Time × Rate / 100
```

Where:

* `Principal` is the initial amount
* `Rate` is the annual interest rate
* `Time` is the period in years

## Features

* Simple Bash command-line script
* User input through terminal
* Basic arithmetic calculation
* Git and GitHub practice repository
* Includes contribution guidelines
* Includes code of conduct
* Includes restricted academic license

## Technologies Used

* Bash
* Shell Script
* Git
* GitHub

## Coursera Submission

This project was developed as part of the IBM Introduction to Git and GitHub course on Coursera.

It is intended to demonstrate repository setup, documentation, licensing, contribution guidelines, code of conduct usage, and basic script execution.

## Contribution Guidelines

Contributions, bug reports, bug fixes, documentation improvements, enhancements, and ideas are welcome.

Please refer to the [CONTRIBUTING.md](CONTRIBUTING.md) file for more details.

## Code of Conduct

This project includes a Contributor Covenant Code of Conduct.

Please refer to the [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) file for more details.

## License and Terms of Use

This project is under a restricted license for academic purposes. Please refer to the [LICENSE.txt](LICENSE.txt) file for more details regarding prohibited use, commercial restrictions, redistribution limitations, and academic integrity requirements.

This code may not be copied, reused, modified, submitted, or redistributed as part of Coursera assignments, final projects, academic coursework, or commercial projects.
