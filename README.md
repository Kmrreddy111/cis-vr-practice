# CIS-VR Practice Desk

[Launch the practice site](https://kmrreddy111.github.io/cis-vr-practice/)

200 independent study questions mapped to the supplied CIS-VR blueprint. Each question includes a concept cue, exact-set grading, an explanation and a direct ServiceNow documentation link. Some linked articles describe a specific release or workspace experience. Use the release selector in the documentation when comparing with your instance.

| Domain | Weight | Questions |
| --- | ---: | ---: |
| Applications and modules | 25% | 50 |
| Getting data into VR | 25% | 50 |
| Tools to manage VR | 23% | 46 |
| Automating VR | 20% | 40 |
| Dashboards and reports | 7% | 14 |

Choose a domain or start the full bank. Submit before advancing. Continue practice restores the current question and your choices in the same browser profile. Use Answer review to revisit explanations or start another attempt. The overview includes an interactive host detection state roll-up example.

## Local use and updates

Open `index.html` locally or serve this directory with a static web server. GitHub Pages publishes the root of `main`. Add questions to `questions.js` with stable unique IDs, zero-based answer indices, and a matching entry in `SOURCES`. Retain existing IDs and option order to preserve saved answers. Update the blueprint counts and weights when expanding the bank.

