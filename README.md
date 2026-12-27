# Aarya V

Bachelor of Science student at the University of Melbourne building systems software, data pipelines, and interactive mathematical tools.

[LinkedIn](https://www.linkedin.com/in/aarya-vivek) · [YouTube](https://www.youtube.com/@pihedron) · [Email](mailto:aarya.v.web@gmail.com)

![Databricks](https://img.badges.sh/Databricks-Gen%20AI-8acaff?style=for-the-badge&labelColor=ff3622&labelTextColor=FFFFFF&messageTextColor=1b3139&labelFont=Google+Sans+Flex&messageFont=Google+Sans+Flex&labelFontWeight=600&messageFontWeight=800&letterSpacing=2&logo=databricks&logoColor=FFFFFF)
![Power BI](https://img.badges.sh/Microsoft-Power%20BI-f1c911?style=for-the-badge&labelColor=251d20&labelTextColor=FFFFFF&messageTextColor=232021&labelFont=Google+Sans+Flex&messageFont=Google+Sans+Flex&labelFontWeight=600&messageFontWeight=800&letterSpacing=2)

## Featured Engineering

### [vectored](https://hshmp.github.io/vectored)

Dynamic DataFrame library for real-time analytics and reactive user interfaces in Dart published on [pub.dev](https://pub.dev/packages/vectored).

- columnar data processing
- `typed_data` and SIMD operations
- live column aggregations after mutation resulting in better asymptotic performance
- algebraic aggregation types with `Monoid`, `CommMonoid`, `CommGroup` tiers for specialised gains
- mirror iterative segment tree for fast point updates and range queries on `Monoid`
- live GROUP BY views featuring lazy updates
- custom streamable 0 copy storage format with warm summaries

### [fib](https://github.com/pihedron/fib)

Arbitrary-precision Fibonacci number calculator in Rust computing the twenty-millionth term in under 1 second.

- custom fast doubling implementation tracking Fibonacci and Lucas number state pairs
- avoids matrix squaring overhead by exploiting Lucas number duality for large-integer arithmetic
- handles negative indices and arbitrary-precision bigints without precision loss
- paired with an algorithmic explainer video reaching over 50k views on [YouTube](https://www.youtube.com/watch?v=6ZyTqfFCnjg)

### [energy-forecasting](https://github.com/hshmp/energy-forecasting)

End-to-end Databricks lakehouse pipeline forecasting regional electricity grid demand.

- automated ingestion of 5-min interval AEMO price and demand data for Victoria into Unity Catalog Bronze volumes
- silver layer deduplication and filtering into managed Delta tables
- feature engineering in gold with cyclic trigonometric encodings, demand lag steps, and rolling averages
- trained XGBoost model on full-year 2024 data
- export pipeline feeding an interactive Power BI dashboard tracking grid load

### [ascii_stream](https://github.com/hshmp/ascii_stream)

Real-time terminal video player written in Rust for the Windows console.

- child process pipeline streaming raw RGB video frames from ffmpeg over standard output
- real-time luminance mapping to ASCII characters with 24-bit ANSI truecolor escape sequences
- interactive playback engine with frame pacing, runtime speed adjustment, and throttled non-blocking scrubbing
- win32 console buffer manipulation with automated window sizing and vertical font squish correction

### Interactive STEM Education [IGCSE Kit](https://github.com/hshmp/igcsekit) & [IGCSE Pages](https://github.com/pihedron/igcse)

Education tools for the Cambridge syllabus built with SvelteKit and TypeScript.

- [set theory visualizer](https://igcse.pages.dev/exams/cie/0580/1) parsing boolean algebra expressions into dynamic SVG Venn diagram region highlights
- reactive number theory engine computing prime factor decomposition ladders, factor combinations, and divisor relationships
- in-browser [pseudocode compiler](https://igcsekit.vercel.app/igcse/computer_science) for Cambridge IGCSE Computer Science with Monaco editor integration
- interactive logic gate truth table generators and biology Punnett square simulators

## Technical Focus

- systems programming and video processing in Rust, C++, Python
- cloud data pipelines on Databricks using Delta Lake, PySpark, and Unity Catalog
- explorable explanations and reactive UI built with SvelteKit and TypeScript
- data analysis in Python, R, SQL, Power BI
- algorithmic optimisation in C, C++, Dart

## Achievements

- Databricks Certified Generative AI Engineer Associate
- Microsoft Certified Power BI Data Analyst Associate PL-300 with 900+ score
- #11 nationally in the New Zealand Informatics Competition 2024
- Education Officer at the University of Melbourne Competitive Programming Club
- Best First Year Award in University of Melbourne Competitive Programming Club Championship
