# Multiple_Character_Occurance



General strps of code
First take the input from the user
create the fucntion which takes the input MAP colletcion
First check that input string is empty 
if the string has value then
check the characte already exists in the MAP
if character not present add the character and then update the count to 1
if character already present then get the count of that character
Update the count against the charater
At the end return the MAP havind character with respect count




Here is the code
package Exercise;

import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

public class Multiple_Character_Occurance {

	
	
	public static Map<Character, Integer> characterOccurence(String input) {
        
		// check string is empty or not
		if (input == null) {
        	System.out.println("Input must not be null");
            
        }

        Map<Character, Integer> result = new HashMap<>();

        //Convert string into lower case
        //remove all the spaces
        String inputString = input.toLowerCase().replaceAll("\\s+", "");

        //Loop through the string
        for (int i = 0; i < inputString.length(); i++) {
            char currChar = inputString.charAt(i);

            // get the current character
            if (!result.containsKey(currChar)) {
                result.put(currChar, 1);
            } else {
            	// get the current character count
                int currCount = result.get(currChar);
                result.put(currChar, currCount + 1);
            }
        }

        return result;
    }

    public static void main(String[] args) {
        
        Scanner scanner = new Scanner(System.in);

        System.out.print("Enter your string: ");
        String InputString = scanner.nextLine();   // Reads full line (including spaces)
        scanner.close();
        Map<Character, Integer> output = characterOccurence(InputString);
        System.out.println("Number of character occurance" + output);
    }

}
