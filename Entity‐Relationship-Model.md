```mermaid
classDiagram
	class Learner {
		- name: String
		- email: String
		- password: String
	}

	class Profile {
		- bio: String
	}

	class JobExperience {
		- title: String
		- company: String
		- startDate: Date
		- endDate: Date
	}

	class Education {
		- degree: String
		- institution: String
		- graduationYear: int
	}

	class Skill {
		- name: String
		- description: String
		- proficiency: int [0-10]
	}

	class Project {
		- name: String
		- description: String
		- startDate: Date
		- endDate: Date
	}

	Learner <--> Profile

	Profile --> JobExperience
	Profile --> Education
	Profile --> Project: TopProjects

	Education "1" --> "n" Skill
	JobExperience "1" --> "n" Skill
	Project "1" --> "n" Skill

```