`@bot triage {high,medium,low,P-high,P-medium,P-low}`

The configuration for this feature is:

```toml
[triage]
remove = ["I-nominated"] # the set of labels to remove when this command is invoked
high = "P-high"
medium = "P-medium"
low = "P-low"
```