# Hotel-food-ordering-system-
Food ordering system using c code


#include <stdio.h>
#include <string.h>

struct FoodItem {
    char name[30];
    float price;
};

int main() {
    struct FoodItem menu[] = {
        {"Pizza", 200},
        {"Burger", 100},
        {"Pasta", 150},
        {"Sandwich", 80},
        {"Coffee", 50}
    };

    int menu_size = 5;
    char input[200];
    char food_name[30];
    int quantity;
    float total = 0;
    int found;

    printf("=================================\n");
    printf("      WELCOME TO THE HOTEL\n");
    printf("=================================\n");

    printf("\n--- MENU ---\n");
    for (int i = 0; i < menu_size; i++) {
        printf("%d. %s\tRs. %.2f\n", i + 1, menu[i].name, menu[i].price);
    }

    printf("\nEnter the food items you want (separated by spaces): ");
    scanf(" %[^\n]", input);

    printf("\n--- ORDER DETAILS ---\n");

    char *token = strtok(input, " ");
    while (token != NULL) {
        found = 0;
        for (int i = 0; i < menu_size; i++) {
            if (strcasecmp(menu[i].name, token) == 0) {
                printf("Enter quantity for %s: ", menu[i].name);
                scanf("%d", &quantity);

                if (quantity <= 0) {
                    printf("Invalid quantity for %s. Skipped.\n", menu[i].name);
                    found = 1;
                    break;
                }

                float item_total = menu[i].price * quantity;
                total += item_total;

                printf("%s x %d = Rs. %.2f\n", menu[i].name, quantity, item_total);
                found = 1;
                break;
            }
        }

        if (!found) {
            printf("%s is not available on the menu.\n", token);
        }

        token = strtok(NULL, " ");
    }

    printf("\n=====================\n");
    printf("Total Bill: Rs. %.2f\n", total);
    printf("=====================\n");
    printf("Thank you for choosing us!\n");

    return 0;
}
