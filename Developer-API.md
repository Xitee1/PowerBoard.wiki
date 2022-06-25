### Things you can do with the API:
- Create custom placeholders
- Update a score or set your own scoreboard
- Set a custom prefix/suffix (coming soon)
- Set a custom tablist (planned)

**Don't forget to put "PowerBoard" as depend or softdepend.**

## Custom Placeholders
```java
CustomPlaceholders ph = new CustomPlaceholders() {
    @Override
    public String replace(Player p, String s) {
        if(s.contains("%my_placeholder%")) { // Check if placeholder is in string to prevent unnecessary code executions
           // In here you can put any code that is necessary for the replacement

            s = s.replace("%my_placeholder%", "It works!"); // Replace the placeholder
        }

        // Here you can add as many placeholders as you like

        return s; // Return the string with replaced placeholders
    }
};
PowerBoardAPI.registerCustomPlaceholders(ph);
```
## Scoreboard API
You can set or remove the scoreboard.
Set the boolean to false if you want to use a PowerBoard scoreboard (a scoreboard that is configured in the PB config). This can be useful if you don't want that everyone gets a scoreboard when he joins. But for this you also have to disable the scoreboard in PB's config.yml. If it is disabled in the config.yml no player gets a scoreboard clearly. But you can then use this API to give a specific player a scoreboard which is configured in PB.

If you want a completely custom scoreboard (which is only set and changed trough the API), set it to true. Then the scoreboards from PB won't be applied. You have to set it yourself with the setTitle and setScore methods.

```java
PowerBoardAPI.setScoreboard(p, true/false);
PowerBoardAPI.removeScoreboard(p);
```
<br><br>
If you want to update a single line, use this.
Set the boolean to true if you have placeholders in the string.
```java
// Change the text of the score with the ID 2 to "Hello World"
PowerBoardAPI.setScoreboardScore(p, "Hello World", 2, false);
```
<br><br>
If you want to set your own scoreboard without the provided config files, use this.
You have to disable the scoreboard in the `config.yml` to use this!

Set the boolean to true if you have placeholders in the string.
```java
// Register the player's scoreboard. You only need this if you want to set a new scoreboard or overwrite an existing one.
PowerBoardAPI.setScoreboard(p);

// Set the title
PowerBoardAPI.setScoreboardTitle(p, "This is the title", false);


// You can either set all scores at once with an array or all individually.
// You can set up to 14 scores. If you set more, not all of them will show up beacuse it is limited by MC!

// With array
ArrayList<String> scores = new ArrayList<>();
scores.add("Score 1");
scores.add("Score 2");
scores.add("Score 3");
PowerBoardAPI.setScoreboardScores(p, scores, false);

// Individually
PowerBoardAPI.setScoreboardScore(p, "Hello World", 1, false);

```
## Ranks
Coming soon

## Tablist
Planned, can take a while