# Research-paper-on-User-Experience-with-cognitive-science-and-ai-approach
This is a empirucal reserach paper analysing the user experinece when adaptive persnalised mode is added with the help of ai to reduce cognitive load comparitively with static interferance
## What the Study Tested
Participants read content on healthy eating habits across two setups[cite: 70, 91]:
- **Static layout:** A uniform text layout read by everyone[cite: 70, 91].
- **Adaptive personalised layout:** A coded interface generated through a temporary Adaptive UI researcher AI toolkit that adjusted to the reader's state and preferred reading mode[cite: 70, 91].

To reduce order effects, participants read the two modes in alternating sequences across sessions[cite: 71].

## How Data Was Collected and Analysed
- **Participants:** 40 students aged 15–25 (school, undergraduate, and postgraduate students) across six field visits in Gurugram, including settings at SGT University, tuition centres, a library, and Jagdamba Medical Center[cite: 68, 92, 93, 94].
- **Survey:** Two separate Google Forms using the Short User Experience Questionnaire (UEQ-S) on a `-3` to `+3` scale, plus an extra question in the static form asking what caused distraction while reading[cite: 70, 71, 90].
- **Observation metrics:** Blink rate, reading speed, eye fixation time, facial expressions (such as squinting or frowning), and manual position or posture adjustments[cite: 71, 72].
- **Analysis:** Data was processed with the UEQ analysis tool and Python (`NumPy`, `pandas`, `matplotlib`)[cite: 73].

## Key Findings
- **UEQ-S scores improved with the adaptive mode:** Overall UEQ-S rose from `0.250` in the static mode (`0.288` pragmatic, `0.212` hedonic) to `1.900` in the adaptive mode (`1.906` pragmatic, `1.894` hedonic)[cite: 74, 76]. Across all eight UEQ-S items, scores moved from compressed neutral values below `1.0` in static mode to above `1.5` (peaking at `2.1`) in adaptive mode[cite: 75, 77].
- **Screen exhaustion drove static distractions:** In the static reading mode, `60.0%` of reported distractions came from screen exhaustion, `25.0%` from external environment, and `15.0%` from internal boredom[cite: 79].
- **Reading behaviour shifted between modes:** Participants showed lower blink rates, slower reading speeds, and longer eye fixation times in static mode, compared with higher blink rates, faster reading speeds, and shorter eye fixation times in the personalised mode[cite: 81, 82, 83].

## Main Takeaway
Most students preferred the adaptive personalised mode over the static layout[cite: 78, 83, 92]. The report concludes that user-controlled, co-adaptive interfaces help reduce visual strain, screen exhaustion, and cognitive load better than rigid static layouts[cite: 84, 87].

## Limitations to Keep in Mind
- No automated eye-tracking hardware was used; observations relied on live manual checks and user selection, which carries observer and scoring subjectivity[cite: 85].
- Testing used a short reading task on a single topic across field locations with natural noise and lighting changes, rather than complex multi-page apps in a controlled lab[cite: 85, 86, 91].
- ## Author
- Unnati
