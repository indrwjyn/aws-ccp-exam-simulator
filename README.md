# AWS CCP Exam Simulator

Static HTML simulator for the AWS Certified Cloud Practitioner (CLF-C02) exam. Includes a timed 65-question exam mode and a study mode with per-option explanations, in Indonesian and English. Unofficial, not affiliated with AWS.

**Live demo:** https://aws-ccp-simulator.vercel.app

## Features

- **Exam mode:** 65 random questions per attempt, drawn by the official CLF-C02 domain weights, with a 90-minute timer and a pass mark of 70%.
- **One question at a time:** move with Previous / Next, or jump to any number from the navigation popup.
- **Check Answer:** locks your choice, marks the correct option and shows the explanation immediately.
- **End Exam:** shows your score as a percentage, pass or fail status and a breakdown per domain.
- **Study mode:** lists the entire question bank with correct answers and explanations of every option, no timer.
- **Bilingual:** switch between Indonesian and English at any time.
- **No backend, no build step, no dependencies.** A single `index.html` file.

### Domain weights used in exam mode

| Domain | Weight | Questions |
| --- | --- | --- |
| Cloud Concepts | 24% | 15 |
| Security and Compliance | 30% | 20 |
| Cloud Technology and Services | 34% | 22 |
| Billing, Pricing and Support | 12% | 8 |

## Run locally

Open `index.html` in any modern browser. No server is needed.

Or serve it with a static server:

```bash
npx serve .
```

## Deploy

The project is a plain static site, so it deploys to Vercel, Netlify or GitHub Pages as is.
On Vercel, import the repository, keep the framework preset on **Other**, leave the build command and output directory empty, and deploy.

## Question bank

The bank contains more than 360 questions with four options each, a correct answer and a short explanation for every option.
Some questions were adapted from a personal practice bank and rewritten with new options and explanations.
Answer keys and explanations were written independently and may contain mistakes, so verify important points against the official [AWS documentation](https://docs.aws.amazon.com/) and the official [CLF-C02 exam guide](https://aws.amazon.com/certification/certified-cloud-practitioner/) before relying on them.

## Disclaimer

This is an unofficial study project. It is not affiliated with, endorsed by or sponsored by Amazon Web Services. AWS, Amazon Web Services and AWS Certified Cloud Practitioner are trademarks of Amazon.com, Inc. or its affiliates. The questions are not real exam questions and passing this simulator does not guarantee passing the real exam.

## License

Add a license of your choice (for example MIT for the code).
