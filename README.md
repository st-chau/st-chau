<h1 align="left">Hi 👋, I'm Stephanie Chau</h1>
<h3 align="left">Computer Engineering @ Purdue University</h3>

<h3 align="left">📖 𝙰𝚋𝚘𝚞𝚝 𝙼𝚎:</h3>

```python
class Stephanie:
    def __init__(self):
        self.username = 'st-chau'
        self.name = 'Stephanie Chau'
        self.contact = 'stephanieachau@gmail.com'
        self.position = 'Computer Engineering Student'
        self.year = 'Sophomore'
        
        self.code = {
            'languages': ['C', 'C++', 'Python', 'SystemVerilog', 'MATLAB', 'JavaScript', 'SQL'],
            'hardware_tools': ['KiCad', 'LTspice'],
            'database': ['MongoDB', 'MySQL'],
            'devops_tools': ['Git', 'GitHub', 'GitLab', 'GitHub Actions'],
            'data_science': ['Pandas', 'Jupyter Notebook', 'Excel'],
            'concepts': [
                'Embedded Systems', 
                'Digital Logic Design', 
                'Data Structures & Algorithms', 
                'Machine Learning'
            ]
        }

    def __str__(self):
        return f'{self.name} | {self.position}'

if __name__ == '__main__':
    me = Stephanie()
    print(me)
