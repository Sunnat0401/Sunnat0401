<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=200&section=header&text=Sunnat%20Toxtaqulov&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Frontend%20Developer%20%E2%80%A2%20Uzbekistan&descAlignY=58" width="100%" alt="Sunnat Toxtaqulov, Frontend Developer" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&duration=3000&pause=800&center=true&vCenter=true&width=600&lines=I+build+fast%2C+responsive+web+interfaces;React+%E2%80%A2+Redux+%E2%80%A2+Zustand+%E2%80%A2+Tailwind+CSS;Turning+business+problems+into+products" alt="Typing introduction" />

[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sunnattoxtaqulov4444@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://instagram.com/toxtaqulovsunnat)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@user-re4xy6ww9b)

</div>

## 👨‍💻 About Me

```js
const sunnat = {
  role: "Frontend Developer",
  location: "Uzbekistan",
  workingOn: "Autozoom",
  focus: "React",
  askMeAbout: "the problem your company needs to solve",
};
```

## 🚀 Featured Work

### [Autozoom](https://www.autozoomrental.com/)
Car rental website that I am currently working on.

➡️ More projects in [my repositories](https://github.com/Sunnat0401?tab=repositories).

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=html,css,sass,js,react,redux,tailwind,bootstrap,git,github,vscode&perline=11" alt="HTML, CSS, Sass, JavaScript, React, Redux, Tailwind CSS, Bootstrap, Git, GitHub, VS Code" />

![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white)
![Trello](https://img.shields.io/badge/Trello-0052CC?style=flat-square&logo=trello&logoColor=white)

</div>

## 📊 GitHub Analytics

<div align="center">

<img height="170" src="https://github-stats-extended.vercel.app/api?username=Sunnat0401&show_icons=true&theme=tokyonight&hide_border=true" alt="GitHub stats" />
<img height="170" src="https://github-stats-extended.vercel.app/api/top-langs?username=Sunnat0401&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />

<img src="https://streak-stats.demolab.com?user=Sunnat0401&theme=tokyonight&hide_border=true" alt="GitHub streak" />

</div>

## 🐍 Contributions

name: Generate contribution snake

on:
  schedule:
    - cron: "0 0 * * *"
  workflow_dispatch:

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/snake.svg
            dist/snake-dark.svg?palette=github-dark
      - uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12&height=100&section=footer" width="100%" alt="" />
