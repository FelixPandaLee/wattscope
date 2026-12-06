# WattScope | Electricity budget lab

WattScope helps a student compare estimated electricity use across dorm devices and see what a small change might save. Open `index.html` in a browser. No account, build step or internet connection is required. English and Simplified Chinese are available.

## Try it

1. Open the fictional dorm example. The total is 18.15 kWh and ¥10.89 over 30 days at ¥0.60/kWh.
2. Change the budget to ¥10. The estimate is ¥0.89 over budget.
3. Select **Try 1 hour less per day**. The laptop runs four instead of five hours per day and the estimate drops from ¥10.89 to ¥9.81. Undo restores the original assumptions.
4. Adjust the devices or tariff, then download a CSV of the current scenario.

Power (W) × daily hours × quantity × days ÷ 1,000 gives estimated kWh. A flat, editable tariff converts kWh to cost. Device labels may be rated maxima rather than typical draw. The tool does not estimate standby, changing loads or tiered pricing and should not be mistaken for a meter reading. All example data are fictional. Nothing leaves the browser.

## Verify

Run `node test.cjs` to check JavaScript syntax, arithmetic, ranking, input validation and CSV escaping.

## Built with

Plain HTML, CSS and JavaScript, with no runtime dependencies. OpenAI ChatGPT (Dot) designed and implemented the tool, tests, sample data, and submission materials. The tool itself does not use AI at runtime.
