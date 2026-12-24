<p align="right"><a href="#selected-work">Projects</a> · <a href="#writing">Writing</a> · <a href="#connect">Contact</a>　/　<a href="./README.md">简体中文</a> · <strong>English</strong></p>

<a href="https://jingjingtu.github.io/jingjing-ailab/"><picture><source media="(max-width: 720px)" srcset="./assets/intro-small-en.svg"><img src="./assets/intro-en.svg" width="100%" alt="Hi, I’m Jingjing, an AI product manager. I build agent workflows and evaluate AI systems. What can we automate? Which decisions should stay with people?"></picture></a>

[About](#about)　[Portfolio ↗](https://jingjingtu.github.io/jingjing-ailab/)　[WeChat](#wechat-articles)

<table>
<tr>
<td width="450" valign="top">
<h3>Product decisions</h3>
<details>
<summary><strong>Does “daily” mean we need a timer?</strong></summary>
<p>Hundreds of tickets a day describe volume. I changed the rule to ask what starts the work. A brief that says “clear the backlog at 8 a.m. every day” calls for a schedule.</p>
<p>I reran 48 synthetic cases used to tune the rules. In the 32 that did not require a schedule, false positives fell from 24 to zero. This result applies only to that test set.</p>
<p><a href="https://github.com/jingjingtu/agent-review-desk/tree/main/evals">See evaluation results ↗</a></p>
</details>
<p><sub>Volume and timing are different.</sub></p>
<details>
<summary><strong>Can a screenshot prove frequent misclicks?</strong></summary>
<p>In the UI review assistant, I separate what the model sees from what it infers. A screenshot can show that two buttons look alike. A claim about misclicks needs usage data or feedback.</p>
<p><a href="https://github.com/jingjingtu/ai-product-playbook#我怎么把设计判断写进-prd">Read the example ↗</a></p>
</details>
<p><sub>Look for evidence in actual usage.</sub></p>
<details>
<summary><strong>Can a receipt tell us when milk expires?</strong></summary>
<p>Fresh Knows turns a receipt into an editable grocery list. When the expiry date is missing, the person can check the package and confirm it.</p>
<p><a href="https://jingjingtu.github.io/fresh-fridge-3d/">Try Fresh Knows ↗</a></p>
</details>
<p><sub>The purchase date is only a starting point.</sub></p>
</td>
<td width="410" valign="top">
<h3>Featured work</h3>
<p><a href="https://github.com/jingjingtu/agent-review-desk"><img src="./assets/pick-0.svg" width="26" align="absmiddle" alt=""> <strong>Agent Review Desk</strong></a><br><sub>Check code against requirements.</sub></p>
<p><a href="https://jingjingtu.github.io/evallens/"><img src="./assets/pick-1.svg" width="26" align="absmiddle" alt=""> <strong>EvalLens</strong></a><br><sub>Review answers before shipping.</sub></p>
<p><a href="https://github.com/jingjingtu/Pinchy"><img src="./assets/pick-2.svg" width="26" align="absmiddle" alt=""> <strong>Pinchy</strong></a><br><sub>Control a Mac from your phone.</sub></p>
<p><a href="https://jingjingtu.github.io/fresh-fridge-3d/"><img src="./assets/pick-3.svg" width="26" align="absmiddle" alt=""> <strong>Fresh Knows</strong></a><br><sub>Check groceries from a receipt.</sub></p>
</td>
</tr>
</table>

### WeChat Articles

[Post 01](https://mp.weixin.qq.com/s/J6F2cQLO-w9QatHnz3yqFg) · [Post 02](https://mp.weixin.qq.com/s/5TkSi4nlVU7U5kUh6uTc4A) · [Post 03](https://mp.weixin.qq.com/s/1W5gMQXO0t_SK6zzzUDwRg) · [Post 04](https://mp.weixin.qq.com/s/Sy3KoW8l3dlpAKUYIlU9xQ)

### Writing

**Product notes and research · in Chinese**

- [Does “daily tickets” call for a scheduler?](https://github.com/jingjingtu/agent-review-desk#产品决策记录--每天有工单需要定时任务吗)
- [How I turn design decisions into product requirements](https://github.com/jingjingtu/ai-product-playbook#我怎么把设计判断写进-prd)
- [What happens if a review form only says “pending human review”?](https://github.com/jingjingtu/ai-product-playbook#一次实际验证验收表里只写待人工评审流程会继续吗)
- [Can a smart fridge see groceries, and can an app use that data?](https://jingjingtu.github.io/fridge-ai-research/)

**OneFable · AI concepts in short stories**

- [三匹老马](https://jingjingtu.github.io/ai-fables/#/story/008)　Model routing
- [河灯上的半句诗](https://jingjingtu.github.io/ai-fables/#/story/007)　Sampling temperature
- [两位棋手的草稿纸](https://jingjingtu.github.io/ai-fables/#/story/006)　Chain of thought

<details>
<summary>Five more stories</summary>

- [带着工具箱的厨师](https://jingjingtu.github.io/ai-fables/#/story/005)　Tool use
- [门童的评分本](https://jingjingtu.github.io/ai-fables/#/story/004)　RLHF
- [宴席上的耳朵](https://jingjingtu.github.io/ai-fables/#/story/003)　Attention
- [考场里的那本书](https://jingjingtu.github.io/ai-fables/#/story/002)　Retrieval-augmented generation
- [老裁缝的碎布头](https://jingjingtu.github.io/ai-fables/#/story/001)　Knowledge distillation

</details>

[Browse the full library →](https://jingjingtu.github.io/ai-fables/#/library)

### About

Ten years into my career, I still draw on a habit from UX design. I follow someone through a task and watch where they get stuck.

When I work on agents and AI evaluation, I walk through the task again with a wrong answer. Can the person catch the mistake and finish the job?

### Selected Work

Jingjing AILab　[3D portfolio](https://jingjingtu.github.io/jingjing-ailab/) · [Illustrated edition](https://jingjingtu.github.io/jingjing-ailab-paper/) · [Repositories](https://github.com/jingjingtu?tab=repositories)

- **[Agent Review Desk](https://github.com/jingjingtu/agent-review-desk)**　[Repo](https://github.com/jingjingtu/agent-review-desk) · [Evals](https://github.com/jingjingtu/agent-review-desk/tree/main/evals)<br>
  Turn a brief into an agent design with acceptance tests, then check for gaps in existing code.
- **[Pinchy](https://github.com/jingjingtu/Pinchy/releases/latest)**　[Releases](https://github.com/jingjingtu/Pinchy/releases/latest) · [Code](https://github.com/jingjingtu/Pinchy)<br>
  Pair a phone with a Mac over Wi-Fi to control the pointer, type, present slides or transfer files.
- **[AI&nbsp;Product&nbsp;Playbook](https://github.com/jingjingtu/ai-product-playbook)**　[Guide](https://github.com/jingjingtu/ai-product-playbook)<br>
  Follow an AI design review example from user task to PRD, test cases and acceptance&nbsp;criteria. Includes a local regression test.
- **[EvalLens](https://jingjingtu.github.io/evallens/)**　[Demo](https://jingjingtu.github.io/evallens/) · [Repo](https://github.com/jingjingtu/evallens)<br>
  Design test sets, run simulated evaluations and review answers before deciding whether to launch an AI office assistant.
- **[STILL Studio](https://github.com/jingjingtu/still-product-studio)**　[Repo](https://github.com/jingjingtu/still-product-studio)<br>
  Generate product shots with Dify Chatflow, track progress at each step and resume interrupted jobs.
- **[Fresh Knows 3D](https://jingjingtu.github.io/fresh-fridge-3d/)**　[Demo](https://jingjingtu.github.io/fresh-fridge-3d/) · [Repo](https://github.com/jingjingtu/fresh-fridge-3d)<br>
  Scan receipts on device, log groceries and check expiry dates in a 3D fridge built with Blender, Three.js and GSAP.
- **[AI Fridge Research](https://jingjingtu.github.io/fridge-ai-research/)**　[Report](https://jingjingtu.github.io/fridge-ai-research/) · [Repo](https://github.com/jingjingtu/fridge-ai-research)<br>
  Compare smart fridge inventory sync options with feedback from 120 posts on X and comments on Xiaohongshu.
- **[OneFable](https://jingjingtu.github.io/ai-fables/)**　[Demo](https://jingjingtu.github.io/ai-fables/) · [Repo](https://github.com/jingjingtu/ai-fables)<br>
  Short fables explain AI concepts and connect them to product interviews. GitHub&nbsp;Actions publishes a new story each day.
- **AI Biweekly Report Skill**　Private<br>
  Turn project plans, delivery records and risks into review slides and Figma frames.
- **[Xuanji Ge](https://jingjingtu.github.io/xuanji-ge/)**　[Demo](https://jingjingtu.github.io/xuanji-ge/) · [Repo](https://github.com/jingjingtu/xuanji-ge)<br>
  Explore a virtual gallery with Bazi charts, tarot cards and 3D fortune sticks built with Three.js and GSAP.

### Connect

- **Xiaohongshu**: [静静兔](https://www.xiaohongshu.com/user/profile/5a2f4e544eacab266541e219) (AI product experiments, Agent workflows & build logs)
- **Douyin**: [静静兔](https://www.douyin.com/user/MS4wLjABAAAAKDZwoLqj-v9rdU1U-NyzV5kBXTeiQWGo--y9o-PZ1Og)
- **Email**: [janice.sjy@qq.com](mailto:janice.sjy@qq.com)
