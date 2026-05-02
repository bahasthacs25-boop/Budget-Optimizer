import java.util.*;

class Item {
    String name;
    int cost;

    public Item(String name, int cost) {
        this.name = name;
        this.cost = cost;
    }
}

public class BudgetOptimizer {

    public static boolean processKnapsack(List<Item> items, int budget) {
        if (budget < 0) {
            System.out.println("Invalid budget. Budget cannot be negative.");
            return false;
        }

        int n = items.size();
        if (n == 0) {
            System.out.println("Sorry, we don't have any items in our inventory.");
            return true;
        }

       
        Map<Integer, List<List<String>>> dp = new HashMap<>();

       
        
        dp.put(0, new ArrayList<>());
        dp.get(0).add(new ArrayList<>());

        for (Item item : items) {
           
            for (int w = budget; w >= item.cost; w--) {
                if (dp.containsKey(w - item.cost)) {
                    if (!dp.containsKey(w)) {
                        dp.put(w, new ArrayList<>());
                    }

                   
                    for (List<String> combo : dp.get(w - item.cost)) {
                        List<String> newCombo = new ArrayList<>(combo);
                        newCombo.add(item.name);
                        Collections.sort(newCombo); 

                        // Only add if this exact combination isn't already found for this cost
                        if (!dp.get(w).contains(newCombo)) {
                            dp.get(w).add(newCombo);
                        }
                    }
                }
            }
        }

       
        System.out.println("\n--- Recommendation Results ---");
        int optionsFound = 0;
        boolean anyFound = false;

        for (int w = budget; w > 0 && optionsFound < 3; w--) {
            if (dp.containsKey(w)) {
                for (List<String> combo : dp.get(w)) {
                    if (optionsFound < 3) {
                        anyFound = true;
                        optionsFound++;
                        System.out.println("Option " + optionsFound + " (Total Cost: " + w + "):");
                        for (String itemName : combo) {
                            System.out.println("  - " + itemName);
                        }
                        System.out.println();
                    }
                }
            }
        }

        if (!anyFound) {
            System.out.println("Sorry, we don't have any item combinations for that budget.");
        }

        return true;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of items: ");
        while (!sc.hasNextInt()) {
            System.out.println("Please enter a valid number.");
            sc.next();
        }
        int n = sc.nextInt();
        sc.nextLine();

        List<Item> items = new ArrayList<>();
        for (int i = 0; i < n; i++) {
            System.out.println("\nItem " + (i + 1) + ":");
            System.out.print("Enter name: ");
            String name = sc.nextLine();
            System.out.print("Enter cost: ");
            while (!sc.hasNextInt()) {
                System.out.println("Invalid cost. Please enter a number.");
                sc.next();
            }
            int cost = sc.nextInt();
            sc.nextLine();
            items.add(new Item(name, cost));
        }
