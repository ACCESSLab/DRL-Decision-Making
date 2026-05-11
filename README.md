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
- **Scenario 3**: The gap is large enough, so the agent decides to go and crosses between the two oncoming vehicles efficiently.
### Demo Videos
<table>
  <tr>
    <td align="center">
      <b>Scenario 1 - Small gap</b><br><br>
      <a href="https://www.youtube.com/watch?v=yj7dJ9rDuYo">
        <img src="https://img.youtube.com/vi/yj7dJ9rDuYo/mqdefault.jpg" width="500" alt="Scenario 1 - Small gap"/>
      </a>
    </td>
  </tr>
  <tr><td height="20"></td></tr>
  <tr>
    <td align="center">
      <b>Scenario 2 - Medium gap</b><br><br>
      <a href="https://www.youtube.com/watch?v=yH5My2QqiYQ">
        <img src="https://img.youtube.com/vi/yH5My2QqiYQ/mqdefault.jpg" width="500" alt="Scenario 2 - Medium gap"/>
      </a>
    </td>
  </tr>
  <tr><td height="20"></td></tr>
  <tr>
    <td align="center">
      <b>Scenario 3 - Large gap</b><br><br>
      <a href="https://www.youtube.com/watch?v=UtQK4RVELxw">
        <img src="https://img.youtube.com/vi/UtQK4RVELxw/mqdefault.jpg" width="500" alt="Scenario 3 - Large gap"/>
      </a>
    </td>
  </tr>
</table>
