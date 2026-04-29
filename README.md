# Decision-Making for Unprotected Left Turns Using a Deep Reinforcement Learning-Based Method

This research implements a real-time efficient approach for autonomous vehicle decision-making during unprotected left turns at intersections, one of the most challenging driving scenarios. The ego vehicle must navigate through oncoming traffic without the aid of a dedicated left-turn signal.

## Test Scenarios

| Scenario | Gap Between Vehicles | Oncoming Vehicle Speed | Description |
|----------|----------------------|------------------------|-------------|
| **Scenario 1** | 20m | 10 mph | Small gap |
| **Scenario 2** | 30m | 10 mph | Medium gap |
| **Scenario 3** | 60m or more | 10 mph | Large gap |

### Description

- **Scenarios 1 & 2**: The gap is not sufficient to safely pass, so the ego vehicle decides to wait for both oncoming vehicles to cross before turning.
- **Scenario 3**: The gap is large enough, so the agent decides to go and passes between the two oncoming vehicles efficiently.

### Demo Videos

- [Scenario 1 - Small gap](https://drive.google.com/file/d/1jLvoIe2OUj7LwnUJIT5Ww13GOAQiOkAS/view?usp=drive_link)
- [Scenario 2 - Medium gap](https://drive.google.com/file/d/1mQ3MGzxTdGrJ2anAnH5VXV1ZFfrBdaCl/view?usp=drive_link)
- [Scenario 3 - Large gap](https://drive.google.com/file/d/178_c73nlNZKVp9xahR23crZ9Gbygy7w-/view?usp=drive_link)
