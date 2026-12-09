# Engineering walkthrough

## Reproduce the comparison

Use the [README setup](README.md) to start the bundled demo and run the checks.

Run the bundled baseline and candidate services, then inspect one changed response and the waterfall span that attributes it to a request.

## Verify the result

Response comparison uses consistent request inputs and structured evidence. A response regression can be diagnosed separately from latency variation.

## Explain the tradeoff

Local controlled replay helps reproduce a change. Production inference needs comparable request mix, warmup, sampling, and repeatable latency distributions.
