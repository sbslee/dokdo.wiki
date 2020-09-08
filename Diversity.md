Currently, three types of diversity index are supported: ```Shannon```, ```Simpson``` and ```InverseSimpson```:

```
fig, [ax1, ax2, ax3] = plt.subplots(1, 3, figsize=(30, 10))
jejudo.plot_richness(jjd, 'Site', measure='Shannon', ax=ax1)
jejudo.plot_richness(jjd, 'Site', measure='Simpson', ax=ax2)
jejudo.plot_richness(jjd, 'Site', measure='InverseSimpson', ax=ax3)
plt.savefig('diversity.png')
```

![diversity](https://drive.google.com/uc?export=view&id=1ZtIZtV1B7QbHy96NDdm8dujkbN3IfmF0)