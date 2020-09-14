Currently, three types of diversity index are supported: ```Shannon```, ```Simpson``` and ```InverseSimpson```:

```
fig, [ax1, ax2, ax3] = plt.subplots(1, 3, figsize=(30, 10))
jejudo.plot_richness(jjd, 'Site', measure='Shannon', ax=ax1)
jejudo.plot_richness(jjd, 'Site', measure='Simpson', ax=ax2)
jejudo.plot_richness(jjd, 'Site', measure='InverseSimpson', ax=ax3)
plt.savefig('diversity.png')
```

[[images/diversity.png]]

```
jejudo.plot_alpha_diversity(qzv_file='core-metrics-results/shannon_group-significance.qzv',
                            color='Site')
```