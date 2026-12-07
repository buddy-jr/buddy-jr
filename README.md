<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=0891B2&center=true&vCenter=true&width=650&lines=Hi+%F0%9F%91%8B%2C+I'm+Buddy+Senolos+Jr.!;BS+Computer+Science+Student" alt="Typing SVG" />
</div>

<p align="center">
  <a href="https://github.com/buddy-jr">
    <img src="https://img.shields.io/github/followers/buddy-jr?logo=github&style=for-the-badge&color=0891b2&labelColor=0d1117" alt="GitHub Followers" />
  </a>
  <a href="mailto:buddy.senolos@gmail.com">
    <img src="https://img.shields.io/badge/Email-buddy.senolos%40gmail.com-0891b2?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email" />
  </a>
  <a href="https://www.facebook.com/buddybalandraysenolosjr">
    <img src="https://img.shields.io/badge/Facebook-Connect-0891b2?style=for-the-badge&logo=facebook&logoColor=white&labelColor=0d1117" alt="Facebook" />
  </a>
</p>

---
### 👨‍💻 About Me:
- 🎓 **BS Computer Science** student at Northwest Samar State University
- 🌍 **Location:** Calbayog City, Western Samar, Philippines
- 🔭 **Focus:** Building web applications, Building simple mobile application, and exploring full-stack development
- 📫 **Reach me at:** [buddy.senolos@gmail.com](mailto:buddy.senolos@gmail.com)

---

### 🛠️ Tech Stack & Tools

**Languages**
<p align="left">
  <a href="https://www.oracle.com/java/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/java-colored.svg" alt="Java" title="Java" width="38" height="38" /></a>
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/javascript-colored.svg" alt="JavaScript" title="JavaScript" width="38" height="38" /></a>
  <a href="https://www.typescriptlang.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/typescript-colored.svg" alt="TypeScript" title="TypeScript" width="38" height="38" /></a>
  <a href="https://www.python.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/python-colored.svg" alt="Python" title="Python" width="38" height="38" /></a>
  <a href="https://www.php.net/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/php-colored.svg" alt="PHP" title="PHP" width="38" height="38" /></a>
</p>

**Frontend & Database**
<p align="left">
  <a href="https://developer.mozilla.org/en-US/docs/Glossary/HTML5" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/html5-colored.svg" alt="HTML5" title="HTML5" width="38" height="38" /></a>
  <a href="https://reactjs.org/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/react-colored.svg" alt="React" title="React" width="38" height="38" /></a>
  <a href="https://www.mysql.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/mysql-colored.svg" alt="MySQL" title="MySQL" width="38" height="38" /></a>
</p>

**Editors & Tools**
<p align="left">
  <a href="https://code.visualstudio.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/visualstudiocode-colored.svg" alt="VS Code" title="VS Code" width="38" height="38" /></a>
  <a href="https://www.sublimetext.com/" target="_blank" rel="noreferrer"><img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/sublimetext-colored.svg" alt="Sublime Text" title="Sublime Text" width="38" height="38" /></a>
</p>

---

### 🐍 My Contributions

<div align="center">
  <a href="https://github.com/buddy-jr">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/buddy-jr/buddy-jr/output/github-contribution-grid-snake-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/buddy-jr/buddy-jr/output/github-contribution-grid-snake.svg" />
      <img alt="Buddy's GitHub Contribution Snake" src="https://raw.githubusercontent.com/buddy-jr/buddy-jr/output/github-contribution-grid-snake.svg" width="100%" />
    </picture>
  </a>
</div>
// Requirement 1: Class 1
class BankAccount {
  // Requirement 2: Encapsulation (private field)
  #balance = 0;
  constructor(initialBalance) {
    this.#balance = initialBalance;
  }
  // Requirement 3: Method 1
  deposit(amount) {
    // Requirement 4: Conditional
    if (amount > 0) {
      this.#balance += amount;
    }
  }
  // Requirement 3: Method 2
  getBalance() {
    return this.#balance;
  }
}

// Requirement 1: Class 2
class SavingsAccount extends BankAccount {
  addInterest() {
    this.deposit(this.getBalance() * 0.05);
  }
}

const acc = new SavingsAccount(1000);
acc.addInterest();
console.log(acc.getBalance());
Act3.js
Displaying Act3.js.
