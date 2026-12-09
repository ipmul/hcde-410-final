 # Final project proposal
 
In this research project, I aim to compare the share of women authors in assigned university course readings to the share of women authors on US fiction bestseller lists.
 
## Research Question

How does the share of women first authors in assigned course readings compare to the share of women authors on US fiction bestseller lists in the same period?
 
## Hypothesis
 
I expect women make up a larger share of authors on US fiction bestseller lists than of first authors in the assigned readings in undergraduate Syllabi study.
 
## Motivation and problem
 
In my English classes, I have run into course loads that do not appropriately feature authors and stories, especially in classes taught by men. I also have anecdotally been dismissed as a scholar and have been unfairly categorized as someone who only reads romance and chic lit books, solely based on the fact that I am a woman and an avid reader who studies literature I think that this analysis could facilitate a discussion on where male bias against female written literature is cultivated in academic environments, and how it impacts scholarship and media literacy and reading habits outside of the classroom.
 
## Background and related work
 
I have read multiple articles on the divide between male and female reading such as the following: https://www.arts.gov/stories/blog/2025/men-women-split-reading-real-and-persists-amid-historical-rate-declines https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2022/gender-gap-in-reading.html which discuss broader trends in male and female reading. These articles are not enough to perform data analysis on, but gave me a direction to look into data and discover patterns in assigned reading and broader reading trends.
 
## Dataset
 
The data set I plan to center my analysis on is: https://github.com/jenineharris/syllabusStudy
 
The dataset includes data from a study conducted at Washington University in St. Louis. It has information on courses taught, gender makeup of the undergraduate student body, the gender of the instructors, and the gender of the authors of the readings assigned in the selected courses.
 
This dataset is relevant as it provides comprehensive information on the syllabi of the selected courses from the four sectors: humanities; social science; STEM; and other (business, law, design and visual arts). In addition, it includes the gender of the authors, and the gender of the professors assigning these materials.
 
### Additional Dataset
 
https://data.post45.org/posts/international-bestsellers/ , an open source dataset that has monthly data on bestseller lists from 2013-2022. I will only use the United States data as other countries may have different cultural norms around gender and literature, and that is outside of my scope. I will not ignore multiple entries for the same book across different months, and will only count the first author listed if there are multiple.
 
It is relevant as it has data on the book, its ranking and what gender the author is.
 
## Ethical Considerations
 
There are few ethical considerations for this research, apart from the fact that authors who may have changed their gender socially after publication may not be accurately represented in the data. Apart from that, I will not be including names of professors, or other identifiable information. I also will not use this research to enact change, so the impact will be limited to the opinions of my audience and what they do with the research.
 
## Unknowns and Dependencies
 
I do not foresee any limitations or factors that may prevent my completion of the project by the end of the quarter, as I have access to all the data needed.
 
.
 
## Licenses and use terms
 
The use terms are listed as follows in the academic paper: © 2020 Harris et al
This is an open access article distributed under the terms of the Creative Commons Attribution License, which permits unrestricted use, distribution, and reproduction in any medium, provided the original author and source are credited.
 
https://pmc.ncbi.nlm.nih.gov/articles/PMC7592743/#sec012
 
Licence for bestseller data: International Bestsellers (DiLeonardi, Cohen & Sinykin, 2025), https://data.post45.org/posts/international-bestsellers/, licensed CC BY 4.0. It contains monthly fiction bestseller lists from 2013-2022. I will use only the US lists (NYT Hardcover Fiction, top 10, first week of each month) from 2013-2022 to match the syllabus data, count each book once, and use only the first listed author. It is relevant because it records author gender, which lets me compare who is assigned with who is on bestseller lists.
 
## Limitations
 
This project leaves out perspectives from graduate students and their syllabi, and students in other forms of higher education than four year universities. It also does not factor in the role that other contributors, such as past instructors, course designers, or departments, play in syllabi and how their gender makeup impacts the course teachings. The syllabus dataset is also limited as it is specific to one university, as well as universities outside of the US, while the bestseller data covers national lists, so the two are not a perfect match. The bestseller data is also fiction only, while the syllabi include all kinds of readings, and a bestseller list shows what sells, not what people actually read.
 
### What does that mean for what your findings can and can't say?
 
It means that findings must be presented as a descriptive comparison, not as a cause/effect relationship. This study can show whether the share of women authors differs between course readings and bestsellers, and it cannot explain why any gender bias gap exists. It should be read as part of a broader trend that must be answered with nuance in the broader context of conversations around gender bias in academia.
 
## Methodology
 
**Measures:** I'm comparing two proportions: the share of women among first authors of assigned readings (using gender.first.author) and the share of women among authors on US fiction bestseller lists from 2013 to 2022 (DiLeonardi, Cohen & Sinykin, 2025).
 
### Data preparation
 
- Bestsellers: keep US lists only, and use only the first listed author.
- Syllabi: use one row per reading.
- Drop unknown or missing author gender in both datasets and report how many rows that removes.
- Non-binary authors in Syllabi data: if the counts are too small to analyze, report them separately and compare women against all other known categories.
 
**Analysis.** For each dataset, I'll calculate the percentage of authors who are women and a 95% confidence interval around it. The interval shows how much the percentage could shift if I had a slightly different sample. Then I'll compare the two percentages and describe the gap in plain words, including whether the intervals overlap. I chose this because my question is descriptive , so I don't need a more complicated model.
 
### Robustness checks
 
- Use only bestsellers from the years the syllabi cover, since the main analysis compares a ten-year list to a snapshot of syllabi.
- Count list entries instead of unique titles.
- Split the syllabus data by source (syllabi_central).
 
**Presenting findings.** A table of counts and shares, plus a bar chart of the two shares with confidence interval bars.
 
**Reproducibility.** All cleaning happens in the notebook from the original downloaded files, with each filtering step and the rows it removes documented. Data and code go in the public GitHub repo with a README.
 