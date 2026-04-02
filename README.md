<h1 align="left">Hi 👋, I'm Stephanie Chau</h1>
<h3 align="left">Computer Engineering @ Purdue University</h3>

<h3 align="left">📖 𝙰𝚋𝚘𝚞𝚝 𝙼𝚎:</h3>

```python
class Stephanie:
    def __init__(self):
        self.username = 'st-chau'
        self.name = 'Stephanie Chau'
        self.contact = 'stephanieachau@gmail.com'
        self.position = 'Computer Engineer Student'
        self.year = 'Sophomore'
        self.resume = 'coming soon'
        self.skills = {
            'languages': ['C', 'C++', 'Python', 'SystemVerilog', 'MATLAB'],
            'backend': ['Python'],
            'database': ['MySQL', 'MongoDB'],
            'devops': ['GitHub Actions'],
            'frontend': ['HTML', 'CSS', 'JavaScript'],
            'tools': ['Git', 'GitHub', 'GitLab', 'Pandas', 'Jupyter Notebook']
        }

    def __str__(self):
        return f'{self.name} | {self.position}'

if __name__ == '__main__':
    me = Stephanie()
    print(me)
