# Developer-API
What you can do with the API:
- Set a custom scoreboard
- Set a whole scoreboard or just update one score
- Create custom placeholders
- Set a custom prefix/suffix

**Warning: Some things of the API will be updated soon.**

Don't forget to put "PowerBoard" as depend or softdepend

## Placeholders
```java
// Create custom placeholders
CustomPlaceholders ph = new CustomPlaceholders() {
    @Override
    public String replace(Player p, String s) {
 
        if(s.contains("%my_placeholder%")) { // To save a bit performance
            s = s.replace("%my_placeholder%", "It works!"); // Replace the placeholder
        }
 
        return s; // Return the modified string
    }
};
PowerBoardAPI.registerCustomPlaceholders(ph);
```
## Scoreboard
```java
// set / remove the scoreboard for a specified player
PowerBoardAPI.setScoreboard(p);
PowerBoardAPI.removeScoreboard(p);
```
```java
// Set a whole custom Scoreboard
// You have to disable the scoreboard in the config.yml!

PowerBoardAPI.setScoreboard(p); // Set the scoreboard for the player
PowerBoardAPI.setScoreboardTitle(p, title, false); // The boolean indicates if the placeholders should be replaced or not

// You can set up to 14 scores. If you set more, not all of them will show up!
ArrayList<String> scores = new ArrayList<>();
scores.add("Score 1");
scores.add("Score 2");
scores.add("Score 3");
PowerBoardAPI.setScoreboardScores(p, scores, false); // The boolean indicates if the placeholders should be replaced or not

// Update a single score
PowerBoardAPI.setScoreboardScore(p, "Score 3 Updated", 2, false); // The score with the text "Score 3" has now been changed to "Score 3 Updated"
```
## Ranks
Coming soon

## Tablist
Planned, can take a while