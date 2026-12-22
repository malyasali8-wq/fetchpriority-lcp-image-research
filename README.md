# fetchpriority-lcp-image-research
Experimental findings from 120 Chromium page loads investigating fetchpriority, lazy loading, preload and Largest Contentful Paint optimization.
# Fetch Priority and LCP Image Research

A web performance research project by SEOGlint
investigating how image loading instructions influence
Largest Contentful Paint.

## Research Overview

- Browser: Chromium
- Total page loads: 120
- Configurations: 12
- Loads per configuration: 10

## Selected Results

Median LCP with 300 ms additional stylesheet delay.

| Configuration | Median LCP |
|---------------|-----------:|
| Eager + Auto | 319.1 ms |
| Eager + High | 320.7 ms |
| Lazy + High | 485.6 ms |
| Lazy + High + Preload | 317.9 ms |

## Key Findings

- High priority did not override lazy loading
  in the tested configurations.
- Early image discovery affected request timing.
- High priority alone showed no consistent benefit
  on the single-image test page.

## Recommended Investigation

1. Identify the actual LCP element.
2. Inspect image discovery timing.
3. Review lazy-loading behavior.
4. Examine resource priority.
5. Validate preload behavior.
6. Compare repeated performance measurements.

## Limitations

These findings come from controlled Chromium tests.
Production websites and other browser engines may
produce different results.

## Complete Research

[Read the full SEOGlint LCP experiment](https://www.seoglint.com/blog/fetchpriority-high-should-be-applied.html)

## Author

Muhammad Ilyas
Founder of [SEOGlint](https://www.seoglint.com/)
