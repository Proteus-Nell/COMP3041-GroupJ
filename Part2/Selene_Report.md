# COMP3041-GroupJ-Assignment2 [Ethical Analysis Report]

## Introduction

<p style="text-align: justify;">
Selene is an Android menstrual cycle tracker built with Flutter and Dart, developed and maintained by one of the members of Group J. It is distributed as signed APK files through GitHub Releases rather than through an app store such as Google Play or F-Droid. Its primary purpose is to improve access to reproductive health information and broader care options, including medication interaction screening, while being designed around user privacy and data sensitivity.
</p>

<p style="text-align: justify;">
Users can log menstrual flow, symptoms, chronic conditions, intimate activity and fertility biomarkers, and see predictions of their next period. They can also export PDF/CSV summaries of their data and check medication interactions across approximately 5,600 drugs from the Food and Drug Administration’s openFDA datasets.
</p>

<p style="text-align: justify;">
Selene is aimed primarily at privacy-conscious menstruating users, including users in jurisdictions that restrict abortion and patients with conditions such as PMOS/PCOS and endometriosis. Its significance lies in its contrast with commercial period tracking applications (PTAs), which routinely share user data, including personally identifiable information, with data brokers (Zadushlivy et al., 2025). Flo, a tracker with more than 100 million users, settled US Federal Trade Commission allegations that it had shared users’ health data with marketing and analytics firms, including Facebook and Google, despite promising to keep it private (Federal Trade Commission, 2021). Because Selene collects no analytics, the size of its own user base is unknown.
</p>

## Involved Stakeholders

<p style="text-align: justify;">
Selene affects several groups through its design choices and intended audience, particularly menstruating individuals who do not wish to share their data with data brokers.
</p>

### 2.1 Direct Users

1. **Privacy-focused users**: <p style="text-align: justify;"> Users who do not want their personally identifiable or marketable information sold to data brokers. Selene removes this risk by design: the installed APK requests no internet or network permission and disables cloud backup (Appendix B), and because the code is open source, anyone can verify this. The cost falls on the same users, since without a cloud copy a lost phone loses every unexported record. </p>
2. **Users in jurisdictions that restrict reproductive care**: <p style="text-align: justify;"> For these users, period records can become legal evidence (Kelly & Habib, 2023). Selene encrypts its database, and the app warns that encryption “does not protect an unlocked phone” (Figure 4). It cannot defeat forensic extraction tools available to state authorities, such as Cellebrite, and its app lock is off by default (Figure 2). </p>
3. **Users with irregular or short cycles**: <p style="text-align: justify;"> Users with conditions such as PMOS/PCOS or endometriosis rely most on prediction, yet in our backtest their periods fell inside the predicted window 47.7% of the time, against 85.3% for regular users, and 63.7% of their predictions were withheld (Appendix A). Cycles under 15 days are also left out without notice (Figure 8). </p>

### 2.2 Operating Entity & Developer

<p style="text-align: justify;">
Selene is developed and maintained by Mahmoud Sallam in the Proteus-Nell/Selene repository. Because the app collects no data, the developer falls outside GDPR data controller duties and outside the scope of the CCPA and Washington’s consumer health data law. Keeping Selene out of medical device regulation (Keutzer & Simonsson, 2020) also meant leaving out features that would benefit users, such as using biomarkers in cycle prediction.
</p>

<p style="text-align: justify;">
As a single volunteer, the developer has no clinically competent staff to review the app’s medical content and carries sole responsibility for it, while the MIT licence provides the code “as is”, without warranty.
</p>

### 2.3 Data Providers

<p style="text-align: justify;">
Selene bundles data from the Food and Drug Administration’s openFDA datasets and the National Center for Complementary and Integrative Health (NCCIH), so any error in these sources passes directly into the interaction checker.
</p>

<p style="text-align: justify;">
GitHub hosts development and releases, and its public Issues page is the only feedback channel, which shapes how users can report problems (see Issue 4). DuckDuckGo receives the search when users choose to check a medication interaction in their browser.
</p>

### 2.4 Indirect Stakeholders

<p style="text-align: justify;">
Intimate partners and potential children are indirect stakeholders. Partners are affected because intercourse records, which the app calls “the most sensitive thing Selene stores” (Figure 3), also concern them. Potential children are affected because medication and ovulation tracking can shape decisions about conception. Clinicians are affected because the app refers users with highly variable cycles to “a clinician” and exports PDF summaries they may be shown, without knowing how reliable the predictions are. State authorities in restrictive jurisdictions are adversarial stakeholders, whose access the encryption and app lock are meant to resist.
</p>

## Analysis of Ethical Issues using the SE Code of Ethics

### Issue 1: Protection of sensitive data on the device

<p style="text-align: justify;">
<b>Claim.</b> Selene mostly aligns with clause 3.12 (“work to develop software … that respect[s] the privacy of those who will be affected”), but only partially meets it, because its strongest protection is off by default.
</p>

<p style="text-align: justify;">
<b>Evidence.</b> The installed APK requests no internet or network permission and disables cloud backup (Appendix B). Unlike the plaintext database described in Part 1, the database is now encrypted with a key held in Android’s secure key store. Exporting a backup prompts for a passphrase, with “Protect and save” as the main option (Figure 1). However, the app lock is off by default (Figure 2), although the app calls intercourse records “the most sensitive thing Selene stores” (Figure 3).
</p>

<table align="center"><tr><td align="center" valign="top"><b>Figure 1</b><br><i>Passphrase prompt shown when exporting a backup</i><br><img src="figures/figure1.jpeg" width="220"></td><td align="center" valign="top"><b>Figure 2</b><br><i>The "Require unlock" app lock, off by default</i><br><img src="figures/figure2.jpeg" width="220"></td><td align="center" valign="top"><b>Figure 3</b><br><i>Onboarding notice on recording intercourse</i><br><img src="figures/figure3.jpeg" width="220"></td></tr></table>

<p style="text-align: justify;">
<b>Reasoning.</b> Moving to encrypted storage is the work 3.12 asks for. The in-app statement that encryption “does not protect an unlocked phone” and that a forensic tool “may be able to use the key the way the app does” (Figure 4) meets clause 1.04’s duty to disclose “any actual or potential danger to the user”. The default is the weakness: anyone holding an unlocked phone can read intimate records, which could place users at legal or personal risk, and there is still no duress PIN or emergency wipe. The forensic risk from Part 1 is disclosed, not removed.
</p>

<table align="center"><tr><td align="center" valign="top"><b>Figure 4</b><br><i>In-app privacy statement on encryption and its limits</i><br><img src="figures/figure4.jpeg" width="220"></td></tr></table>

<p style="text-align: justify;">
<b>Counterpoint.</b> A default lock requires a phone PIN or fingerprint, and the app explains that the lock “only hides the screen”. Counter-forensic features could also cause accidental deletion of medical records or a false sense of security.
</p>


### Issue 2: Honesty about what the predictions can do

<p style="text-align: justify;">
<b>Claim.</b> Selene aligns with clauses 1.06 and 6.07 in how it describes itself, but diverges from 6.07 for users with irregular cycles, whose predictions are presented with the same confidence although they are right far less often.
</p>

<p style="text-align: justify;">
<b>Evidence.</b> The first screen states that Selene “is not contraception”, “does not give medical advice”, and predicts only from recorded dates (Figure 5). Temperature, mucus and progesterone are “only a record”, and the optional ovulation estimate is off by default as “not accurate enough to plan or avoid pregnancy with” (Figure 6). After we logged cycles of 18 to 82 days, the app showed an 11-day window with “About four out of five times start in this range”, while the same screen reported that it “has been off by about 15 days on average” (Figure 7). The project’s own backtest, which runs the app’s model on 1,000 simulated users (Appendix A), found that 85.3% of regular users’ periods fell inside the window, against 47.7% for irregular users.
</p>

<table align="center"><tr><td align="center" valign="top"><b>Figure 5</b><br><i>Onboarding screen listing what Selene is not</i><br><img src="figures/figure5.jpeg" width="220"></td><td align="center" valign="top"><b>Figure 6</b><br><i>Display settings: phase labels on, ovulation estimate and Learn tab off</i><br><img src="figures/figure6.jpeg" width="220"></td></tr></table>

<table align="center"><tr><td align="center" valign="top"><b>Figure 7</b><br><i>Insights after logging cycles of 18 to 82 days (left: prediction; right: track record)</i><br><img src="figures/figure7.jpeg" width="440"></td></tr></table>

<p style="text-align: justify;">
<b>Reasoning.</b> Clause 6.07 rules out claims that are “speculative … misleading, or doubtful”. Selene’s disclaimers and display of its own error rate are consistent with this requirement. But irregular users see the same “four out of five” sentence, although it holds only about half the time for them, making it misleading under 6.07. Phase labels (“Follicular”, “Luteal”) are also shown by default, although they are inferred from dates.
</p>

<p style="text-align: justify;">
<b>Counterpoint.</b> The users are simulated, and accuracy rises with history: 70.9% for irregular users with 13 or more cycles. The “Wide range” label and the on-screen accuracy figures let a careful user judge the prediction.
</p>


### Issue 3: Fairness to users with irregular or short cycles

<p style="text-align: justify;">
<b>Claim.</b> Part 1 argued that Selene abandons irregular users. Our results are mixed, and we rate Selene as partially meeting clause 1.07.
</p>

<p style="text-align: justify;">
<b>Evidence.</b> The app withholds a prediction once its 80% window reaches 14 days (<code>priors_bundled.dart</code>). In the backtest this happened to 63.7% of irregular users’ predictions, against 5.2% for regular users (Appendix A). Users then see their own figures alongside the message “Cycles that vary this much are worth showing a clinician”, a screen the code says “must never be a dead end” (<code>intervals.dart</code>). Separately, cycles under 15 days are dropped as “implausibly short” (<code>cycle_rules.dart</code>): after we logged four cycles, one of them 12 days long, the app counted three without explanation (Figure 8).
</p>

<table align="center"><tr><td align="center" valign="top"><b>Figure 8</b><br><i>Insights counting three cycles after four were logged</i><br><img src="figures/figure8.jpeg" width="220"></td></tr></table>

<p style="text-align: justify;">
<b>Reasoning.</b> Clause 1.07 asks engineers to “consider … factors that can diminish access to the benefits of software”. Selene does so partly, since withheld predictions still leave users with useful information. But irregular users, who most need help planning, went without a prediction about two times in three, so Part 1’s concern was partly right. This is a design choice rather than a bug: the developer told us the threshold was meant to flag high variance for regular users and did not account for users with endocrine disorders. Users with genuinely short cycles, as in polymenorrhoea, are silently treated as having made a mistake, which also falls short of 6.07.
</p>

<p style="text-align: justify;">
<b>Counterpoint.</b> A window right only half the time would add little, and the 15-day rule filters out spotting and mistyped dates, which are far more common than real 12-day cycles. A one-line notice would fix the short-cycle problem.
</p>


### Issue 4: Accountability and redress for a single-maintainer health app

<p style="text-align: justify;">
<b>Claim.</b> Selene’s testing mostly aligns with clause 3.10, but its reporting channel diverges from clause 6.08 and partly from 3.12.
</p>

<p style="text-align: justify;">
<b>Evidence.</b> The test suite includes “golden vectors” that fail the build if the Dart and Python models disagree, and a check that blocks network permissions. Yet the app’s About section shows only a version number (Figure 9), the Privacy Policy names public GitHub Issues as the only contact route, and the MIT licence provides the code “as is”. No roadmap is published, so users cannot see whether a reported problem will be fixed.
We also found that after we chose “Not now” on the reminders prompt, both reminder switches still showed as on while Android blocked notifications (Figures 10 and 11).
</p>

<table align="center"><tr><td align="center" valign="top"><b>Figure 9</b><br><i>About section, showing only the version number</i><br><img src="figures/figure9.jpeg" width="220"></td><td align="center" valign="top"><b>Figure 10</b><br><i>Reminder switches still on after choosing "Not now"</i><br><img src="figures/figure10.jpeg" width="220"></td><td align="center" valign="top"><b>Figure 11</b><br><i>Android notification settings: notifications blocked for Selene</i><br><img src="figures/figure11.png" width="220"></td></tr></table>

<p style="text-align: justify;">
<b>Reasoning.</b> The automated checks satisfy much of 3.10’s “adequate testing, debugging, and review”, but the reminder bug shows that they miss mismatches between the interface and the operating system. Clause 6.08 asks engineers to take responsibility for “detecting, correcting, and reporting errors”, which depends on user reports. A public tracker forces users to disclose health details to report a problem, against 3.12, so many will not report at all.
</p>

<p style="text-align: justify;">
<b>Counterpoint.</b> Open code lets anyone inspect the app, while a private channel would require collecting contact details, which would conflict with the app’s no-collection design.
</p>


### Summary of judgements


| Issue | Clause | Judgement | Change from Part 1 |
|---|---|---|---|
| 1. Data on the device | 3.12 | Partially meets | Improved: database encrypted; no network permission in APK |
|  | 1.04 | Aligns | New: risks disclosed in-app |
| 2. Honesty of predictions | 1.06, 6.07 (disclaimers) | Aligns | New evidence |
|  | 6.07 (confidence wording) | Diverges for irregular users | New issue, confirmed by backtest |
| 3. Irregular and short cycles | 1.07 (irregular cycles) | Partially meets | Part 1 concern partly confirmed |
|  | 1.07, 6.07 (short cycles) | Partially meets | New issue |
| 4. Accountability and redress | 3.10 | Mostly aligns | New evidence |
|  | 6.08, 3.12 | Diverges | Confirmed |


### Where the Code does not settle the question

<p style="text-align: justify;">
In three places, clauses of the SE Code point in opposite directions and the Code gives no rule for ranking them, so it cannot settle the dilemma alone. The next section examines these tensions.
</p>

1. <b>Privacy against data loss.</b> Disabling cloud backup serves 3.12, but a lost phone loses every unexported record.
2. <b>Competence against independence.</b> Clause 2.01 points to clinical review, which a solo developer cannot afford.
3. <b>Ethical responsibility versus legal liability.</b> Clause 1.01 asks engineers to “accept full responsibility for their own work”, while the MIT licence disclaims all liability.




## Application of Selected Ethical Theories

<p style="text-align: justify;">
In Part 1 we used only Deontology and the Ethics of Care. Here we apply five theories to the evidence above (Utilitarianism, Kantian Deontology, Virtue Ethics, the Ethics of Care and Rawls’ justice as fairness) and use them to resolve the three tensions the SE Code left open. Following Quinn (2020) and Brinkman and Sanders (2013), we also note each theory’s known limits.
</p>

### Consequentialism: Utilitarianism (Bentham and Mill)

<p style="text-align: justify;">
<b>Applying the theory.</b> Bentham (1789) judges an action by the total pleasure and pain it produces, weighed by intensity, duration, certainty and extent. Mill (1863) restates this as the Greatest Happiness Principle. Commercial trackers routinely pass data to third parties, and consumer health data falls outside HIPAA’s protected health information (Zadushlivy et al., 2025). Since <i>Dobbs v. Jackson Women’s Health Organization</i> (2022), such records can be subpoenaed where abortion is criminalised (Kelly & Habib, 2023). Selene removes this harm for every user: the APK has no network permission (Appendix B), <code>assert_no_network.sh</code> blocks any release that requests one, and the database is encrypted. The remaining risks, forensic access to an unlocked phone and the lock being off by default (Figure 2), need physical access, so are far less likely than a server breach or corporate subpoena.
</p>

<p style="text-align: justify;">
The costs of prediction fall unevenly. In the backtest (Appendix A), regular users’ windows were right 85.3% of the time and withheld 5.2%; irregular users’ were right 47.7% and withheld 63.7%. Earle et al. (2021) link inaccurate predictions to anxiety about unintended pregnancy, so the cost is distress, not inconvenience. Still, the 14-day cutoff in <code>intervals.dart</code> is defensible: a window wrong half the time may cause more distress than the honest message “Cycles that vary this much are worth showing a clinician”. The 15-day rule in <code>cycle_rules.dart</code> protects the many who mistype a date at the cost of the few with real short cycles, but drops their cycles silently (Figure 8); a near-costless one-line note is clearly favoured.
</p>

<p style="text-align: justify;">
<b>Limits of the theory.</b> First, the <b>Calculation Problem</b> (Quinn, 2020; Sinnott-Armstrong, 2023). A prosecution is unlikely but catastrophic, a wrong prediction is common but moderate, and the theory cannot reliably weigh them. Selene worsens this: with no telemetry, the developer cannot know how many real users have irregular cycles, and our only figures come from simulated users (<code>synthetic.py</code>). Second, the <b>Justice Problem</b>: utilitarianism ignores who carries the costs. About three-quarters of simulated predictions belonged to regular users (12,414 of 16,604), so a design tuned to them can score well even if almost every cost lands on users with PMOS or endometriosis.
</p>

### Deontology: Kant’s Categorical Imperative

<p style="text-align: justify;">
<b>Universalizability.</b> The first formulation says: “act only in accordance with that maxim through which you can at the same time will that it become a universal law” (Kant, 1785/1998, 4:421). Part 1 argued that releasing health software under the MIT licence’s “AS IS” clause cannot be universalised. Yet “release free code that anyone may inspect, without warranty” universalises fine, as most open-source software shows. What fails is the combined maxim: “present software in medical terms (‘Follicular’, ‘Ovulatory’, ‘Drug Interaction Checker’), give no private channel for reporting harm, and disclaim all liability.” Universalised, no one would answer for any health app, so users could no longer trust the medical language such apps depend on: the maxim destroys the trust it relies on. Gelinas et al. (2023) make this point about exculpatory clauses in mHealth agreements. This explains the 6.08 and 3.12 divergences, although the MIT licence alone is unremarkable.
</p>

<p style="text-align: justify;">
<b>Formula of Humanity and truthfulness.</b> The second formulation forbids treating people “merely as a means” (Kant, 1785/1998, 4:429), which deception does by bypassing their reasoning (Johnson & Cureton, 2025). Part 1 argued that leaving out BBT, cervical mucus and PdG to avoid Class IIa certification under EU MDR Rule 11 (Keutzer & Simonsson, 2020) withheld the truth. Part 2 narrows this. Kant judges the maxim, so omitting biomarkers to save cost is not admirable, but it is not a lie: the app calls the fields “only a record”, never used to estimate ovulation, and keeps the ovulation estimate off by default as “not accurate enough to plan or avoid pregnancy with” (Figure 6). Feeding unvalidated biomarkers into the model would arguably have been less truthful. The real problems are that date-derived phase labels are shown by default as if observed, and that irregular users see the same “four out of five” sentence as regular users, although their rate was 47.7%. Both steer contraception and clinician decisions with information users cannot check, which the Formula of Humanity rules out (cf. 6.07). By contrast, telling users that encryption “does not protect an unlocked phone” (Figure 4) treats them as ends who can judge risk themselves.
</p>

<p style="text-align: justify;">
<b>Limits of the theory.</b> Deontology has a <b>Rigidity Problem</b>: it treats perfect duties as exceptionless and cannot rank duties that conflict (Quinn, 2020). Kant held that one may not lie even to a murderer asking where a friend is hiding (Kant, 1797/1996). Part 1 found the same conflict between ACM 2.3 (respect existing rules) and IEEE I.1 (hold paramount the welfare of the public) for users where reproductive care is criminalised. A strict Kantian could not build a decoy “duress” profile, since it deceives an investigator, yet the duty to protect the user points the other way, and Kant cannot say which wins. Unlike Part 1, we therefore do not count the missing counter-forensic features as a clear violation.
</p>

### Tension 1: Privacy against data loss

<p style="text-align: justify;">
Switching off cloud backup (<code>allowBackup="false"</code>) protects privacy under 3.12, but a lost phone takes every unexported record with it. Utilitarianism supports keeping backup off: a breach of, or subpoena for, a cloud copy would be severe and fall hardest on users where abortion is criminalised (Kelly & Habib, 2023; Zadushlivy et al., 2025), while data loss can be reduced by reminding users to export. Kant agrees, since the export flow treats users as ends who judge their own risk, offering a passphrase before anything is saved (Figure 1) and leaving the choice to them.
</p>

### Tension 2: Competence against independence

<p style="text-align: justify;">
Clause 2.01 points to clinical review, which a solo developer cannot afford; without that compromise the app would not exist. Virtue ethics asks what the design choices say about the developer, and Rawls asks who carries their cost.
</p>

<p style="text-align: justify;">
<b>Virtue ethics.</b> Aristotle (2009, Book II) treats each virtue as a mean between excess and deficiency, guided by practical wisdom. For competence the relevant virtue is humility (Vallor, 2016). Its excess is overreach: default “Follicular” and “Luteal” labels and a “Drug Interaction Checker” across about 5,600 openFDA drugs, without the clinical expertise those names imply. Its deficiency is timidity: not building privacy-respecting health software at all, leaving users with the trackers Zadushlivy et al. (2025) criticise. Selene lands on both sides. Ignoring biomarkers, keeping the ovulation estimate off by default (Figure 6) and showing users their error rate (Figure 7) are humble and honest; the default phase labels and clinical feature names are not. This narrows Part 1’s competence charge: building the app was defensible, but parts of it speak with more authority than the developer has.
</p>

<p style="text-align: justify;">
<b>Justice as fairness.</b> Rawls (1971) asks which rules people would choose behind a “veil of ignorance”, not knowing their own place in society. His Difference Principle allows an inequality only if it benefits the least advantaged: here, users with irregular cycles (PMOS, endometriosis) or genuinely short cycles, and users in hostile jurisdictions. The privacy design passes easily, helping the last group most. The prediction model creates a clear inequality, the accuracy and withholding gap shown above (Appendix A). Rawls tests Part 1’s claim that the “too irregular” result discards biological variance by asking whether the alternative would help the worst-off. A wider window wrong half the time would not; the user’s own figures and a clinician referral arguably do, and irregular users’ accuracy rises to 70.9% after 13 cycles. Behind the veil, one could accept the 14-day cutoff. Two other inequalities fail, burdening the worst-off for nothing in return: the same “four out of five” sentence, which holds for irregular users only about half the time, and cycles under 15 days dropped without notice (Figure 8), treating genuinely short cycles as mistyped dates.
</p>

<p style="text-align: justify;">
<b>Comparison and limits.</b> Both theories accept that the app should exist and object to the confidence wording, for different reasons. Virtue ethics faults the clinical vocabulary even where no one is harmed, because it misrepresents the developer’s competence; Rawls cares about labels only when their cost falls on the worst-off. Rawls also answers utilitarianism’s Justice Problem, asking who carries the cost as well as how large the total is. Virtue ethics meets the Vagueness Problem: “be humble” does not say where the 14-day cutoff should sit. Rawls wrote for society’s basic institutions, not apps, and here the least advantaged can want opposite things: a duress wipe would protect users in hostile jurisdictions but could destroy records a user with PMOS needs to show a clinician.
</p>

### Tension 3: Ethical responsibility against legal liability

<p style="text-align: justify;">
Clause 1.01 asks engineers to “accept full responsibility for their own work”, yet the MIT licence disclaims all liability. Kant showed the combined maxim fails universalisation; we set this against the ethics of care.
</p>

<p style="text-align: justify;">
<b>Ethics of care.</b> Noddings (1984), building on Gilligan (1982), describes care as a relationship between the “one-caring” and the “cared-for”, requiring attention to the other’s needs (engrossment) and complete only when the cared-for can receive and respond to it (Sander-Staudt, n.d.). The relationship is unequal: the user entrusts what the app calls “the most sensitive thing Selene stores” (Figure 3), cannot inspect the model, and may live where those records can be used against them (Kelly & Habib, 2023). Our testing found real care: the passphrase prompt before a backup is saved (Figure 1), lock-screen notifications hidden by default, and a “too irregular” screen that “must never be a dead end” (<code>intervals.dart</code>). Care breaks down at the three points where the Decentralisation Paradox moves burdens onto users. Clinical validation falls to real users, as the model is checked only against synthetic ones (<code>synthetic.py</code>). Forensic protection is theirs to find, as the lock is off by default (Figure 2). Redress is left entirely to them: the only route is public GitHub Issues, so a user whose “late period” reminder never arrives (Figures 10 and 11) cannot report it privately. In Noddings’ terms, Selene <i>cares about</i> users through its design but cannot <i>care for</i> them, since no relationship exists once the APK is installed. Part 1 said the developer abandons users; more narrowly, whatever the intent, the architecture leaves users alone where they depend on it most.
</p>

<p style="text-align: justify;">
<b>Comparison and limits.</b> Kant and care ethics agree that public-only redress is wrong but place the fault differently: Kant in the developer’s maxim, pointing to a change of rule; care ethics in the missing relationship, pointing to a way for users to be heard without handing over their data. Virtue ethics adds that responsibility, like clinical review, cannot be fully practised alone, so part of the gap comes with solo development. Care ethics has its own limit: one can care about everyone but not care for everyone. One volunteer cannot sustain caring relationships with thousands of unknown users, so the theory explains where care fails better than it assigns blame.
</p>

### Comparing the theories

| Issue | Utilitarianism | Kant | Virtue ethics | Care ethics | Rawls |
|---|---|---|---|---|---|
| Offline, encrypted storage (3.12) | Strongly positive | Treats users as ends | Courage, honesty | Caring, but lock off by default | Benefits least advantaged most |
| 14-day prediction cutoff (1.07) | Defensible | No violation | Humility | Caring (“never a dead end”) | Justified |
| “Four out of five” wording, default phase labels (6.07) | Net harm for irregular users | Violates truthfulness | Overreach (lack of humility) | Misleads the dependent party | Burdens the worst-off |
| Cycles under 15 days dropped silently (1.07, 6.07) | Cheap fix, so should be fixed | Withholds relevant truth | Unfair | Cared-for not informed | Unjustified |
| MIT licence and public-only redress (1.01, 6.08) | Not assessed | Combined maxim fails | Deficient responsibility | Abandonment by architecture | Not assessed |

## Critical Reflection

<p style="text-align: justify;">
Testing the app, reading its code and weighing the developer’s justifications showed us that SE Code clauses can pull in opposite directions in a real project: privacy (3.12) against data loss, competence (2.01) against independent development, and full responsibility (1.01, 6.08) against open-source licensing. Our own evidence also narrowed several Part 1 claims: the database is now encrypted, and irregular users are referred to a clinician rather than abandoned.
</p>

<p style="text-align: justify;">
The ethical theories resolved some of these tensions but revealed conflicts of their own. Keeping all data on the device protects users from subpoenas served on the developer, which utilitarianism strongly favours. Yet the same choice means Selene collects no telemetry, so the developer cannot see how many users have irregular cycles or which bugs they meet, such as the reminder bug. This is a concrete form of utilitarianism’s Calculation Problem (Quinn, 2020): the design that best protects privacy also removes the information needed to judge its other consequences.
</p>

<p style="text-align: justify;">
The approaches also disagreed about what counts as enough. The SE Code (1.04) and Kantian deontology were largely satisfied by Selene’s plain disclosures, such as the warning that encryption does not protect an unlocked phone. The Ethics of Care was not: an honest warning still leaves users to act alone, with no relationship through which they can be supported. Rule-based honesty is not the same as care.
</p>

<p style="text-align: justify;">
These conflicts changed how we see professional responsibility. Ethical practice is a proactive judgement about who carries the costs of a design, not a checklist of conditions to meet. They also showed that Selene’s gaps come less from neglect than from its circumstances: a lone developer cannot afford clinical certification or sustain caring relationships with thousands of anonymous users, and the current legal and political climate makes collecting no data the safest choice for users.
</p>

## Recommendations for Improving Ethical Standing

<p style="text-align: justify;">
The following recommendations aim to keep Selene’s intended design and target users while addressing the issues and tensions identified above.
</p>

1. <p style="text-align: justify;"> <b>Fix the reminder synchronisation bug:</b> Selene should read the live Android notification permission at launch and whenever its settings are opened, and warn users when reminders are on in the app but blocked by the system (Figures 10 and 11). This prevents avoidable anxiety over missed period alerts and reflects the responsible engineering that both utilitarianism and the Ethics of Care call for (3.10, 6.08).
</p>

2. <p style="text-align: justify;"> <b>Add a private route for reporting problems:</b> Users should be able to create a bug report with diagnostic data on the device and send it through a channel of their choice, such as email, without the app needing network permission. This gives the “cared-for” a safe way to respond and raise problems, as the Ethics of Care requires, and removes the need to disclose health details in public GitHub Issues (6.08, 3.12).
</p>

3. <p style="text-align: justify;"> <b>Prompt for app locking and backups during setup:</b> During onboarding, offer users the option to turn on “Require unlock”, and an optional local reminder to export a passphrase-protected backup. This reduces data loss under utilitarianism, keeps the decision with the user under Kant’s Formula of Humanity, and narrows the gap between “caring about” and “caring for” users under the Ethics of Care.
</p>

4. <p style="text-align: justify;"> <b>Make prediction confidence honest for every user:</b> Base the confidence sentence on the user’s own past accuracy, which the app already calculates (Figure 7), instead of showing every user “about four out of five times”. Phase labels inferred from dates should be off by default, and users should be told when a cycle under 15 days is left out, with the option to keep it. This removes the 6.07 divergence, gives users information they can rely on, as Kant’s Formula of Humanity requires, and stops burdening the least advantaged for no benefit, as Rawls’ Difference Principle requires.
</p>

## Appendix A: Backtest of the prediction model

<p style="text-align: justify;">
We ran the backtest command included in Selene’s research package (cyclecore backtest) with its default settings: 1,000 simulated users, 18 cycles each, and the project’s fixed random seed, so the results can be reproduced. The model is the Python reference version, which the project’s golden-vector tests keep identical to the model in the app. For each prediction we applied the app’s rule that no window is shown once the 80% window is 14 days or wider (priors_bundled.dart), then counted how often the real cycle length fell inside the 80% window. “Regular” and “irregular” are the simulator’s own categories. The analysis script is available from the group on request.
</p>


<p><i>Table A1. Accuracy of the predictions the app would show, by type of user</i></p>


| Simulated users | Predictions | Withheld (window 14+ days) | Inside 80% window (shown only) | Mean error (days) | Mean window width (days) |
|---|---|---|---|---|---|
| Regular cycles | 12,414 | 5.2% | 85.3% | 2.4 | 6.2 |
| Irregular cycles | 4,190 | 63.7% | 47.7% | 8.4 | 8.7 |


<p><i>Table A2. Share of shown predictions that fell inside the 80% window, by length of history</i></p>


| Cycles of history | 1–3 | 4–6 | 7–12 | 13 or more |
|---|---|---|---|---|
| Regular: inside 80% window | 88.5% | 84.1% | 84.5% | 84.6% |
| Irregular: inside 80% window | 40.8% | 46.7% | 56.0% | 70.9% |
| Irregular: predictions shown | 757 | 362 | 250 | 151 |


## Appendix B: Permissions declared by the installed APK

<p style="text-align: justify;">
We read the manifest of the APK file we installed (selene-1.2.2-arm64-v8a.apk, package io.github.proteusnell.period_tracker, version 1.2.2) with the androguard library.
</p>


<p><i>Table B1. Manifest of the installed APK</i></p>


| Item | Value |
|---|---|
| Permissions requested | POST_NOTIFICATIONS, RECEIVE_BOOT_COMPLETED, SCHEDULE_EXACT_ALARM, USE_BIOMETRIC, USE_FINGERPRINT, VIBRATE |
| Internet or network permission | None |
| Cloud backup (allowBackup) | false |
| Debuggable | Not set (release build) |
