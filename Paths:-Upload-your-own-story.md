![Upload your own story](https://gyazo.com/aaabfbf3019aebeba95d03c0424d3cb1/raw)


Example of how to create a own story: 

![Example of story](https://gyazo.com/e6032d6562adfe9e01511bfb2eb7d25f/raw)


You have to follow these steps to upload your own story:
1. The file starts with a line which is the story's title
2. A new passage starts with :: (two colons) and the passage's title
3. The next line holds the passage's content (content)
4. The last lines of a block list the links
5. Each link gets its own line and is in the form (text)(reference)
6. A block ends with a blank line

If you want to add actions to a link, this is how you do it: 
1. To add one or more actions to a link, you place them under the link to connect them to the link. In the example, the actions gold: +10 and gold: +20 
   are executed when you press the Go To Passage 3 link.
2. The actions consist of an apostrophe at the start, then the action type (health, gold, score or inventory), followed by a colon, space, then the value 
   and a closing apostrophe. The value can be either negative or positive, gold: -20 removes 20 gold for example.
3. If you want to add an item to the inventory, and want it to be represented with the image of the item and not the text, you can use the items you 
   choose from in create character, for example *inventory: +Sword*, or you can use the items from this list: 

![Example of story](https://gyazo.com/4d9f84ca4c3c698d57f321f127832cde/raw)

4. For example: *inventory: +Dragon Claws*, will add the item dragon claws to your inventory. This is case insensitive.
