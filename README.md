/*
  Band Name Generator — Week 7
  - Uses: strcpy, strcat, strncpy, strncat, strchr, tolower/toupper/ctype
  - Reads with fgets
  - Title-cases output regardless of user input
  - Optional: "cheese" Easter egg (case-insensitive)
*/

#include <stdio.h>
#include <string.h>
#include <ctype.h>

#define MAX_IN  256          // generous input buffer
#define MAX_OUT 512          // generous output buffer

/* Trim trailing newline (from fgets). Uses strchr. */
static void trim_newline(char *s) {
    if (!s) return;
    char *p = strchr(s, '\n');
    if (p) *p = '\0';
}

/* Collapse leading/trailing spaces and normalize internal spacing (optional nicety). */
static void trim_spaces(char *s) {
    if (!s) return;
    // left trim
    size_t i = 0;
    while (isspace((unsigned char)s[i])) i++;
    if (i) memmove(s, s + i, strlen(s + i) + 1);

    // right trim
    size_t len = strlen(s);
    while (len > 0 && isspace((unsigned char)s[len - 1])) len--;
    s[len] = '\0';

    // reduce internal runs of whitespace to single space
    char out[MAX_IN];
    size_t w = 0;
    for (size_t r = 0; s[r]; ++r) {
        if (isspace((unsigned char)s[r])) {
            // write one space, then skip the rest
            if (w > 0 && out[w - 1] != ' ') out[w++] = ' ';
        } else {
            out[w++] = s[r];
        }
    }
    out[w] = '\0';
    strcpy(s, out);
}

/* Convert string to Title Case: each word initial uppercase, rest lowercase.
   Uses tolower/toupper/ctype. */
static void to_title_case(char *s) {
    int new_word = 1;
    for (size_t i = 0; s[i]; ++i) {
        unsigned char ch = (unsigned char)s[i];
        if (isalpha(ch)) {
            if (new_word) {
                s[i] = (char)toupper(ch);
                new_word = 0;
            } else {
                s[i] = (char)tolower(ch);
            }
        } else {
            // treat space, hyphen, apostrophe, etc. as separators
            new_word = isspace(ch) || ch=='-' || ch=='\'' || ch=='/';
        }
    }
}

/* Case-insensitive strstr replacement (portable). */
static const char* strcasestr_portable(const char *hay, const char *needle) {
    if (!*needle) return hay;
    size_t nlen = strlen(needle);
    for (const char *p = hay; *p; ++p) {
        size_t i = 0;
        while (i < nlen) {
            unsigned char a = (unsigned char)tolower((unsigned char)p[i]);
            unsigned char b = (unsigned char)tolower((unsigned char)needle[i]);
            if (a != b) break;
            i++;
        }
        if (i == nlen) return p;
    }
    return NULL;
}

int main(void) {
    char color[MAX_IN];
    char snack[MAX_IN];
    char animal[MAX_IN];

    printf("Favorite color: ");
    if (!fgets(color, sizeof(color), stdin)) return 0;
    printf("Favorite snack: ");
    if (!fgets(snack, sizeof(snack), stdin)) return 0;
    printf("Favorite animal: ");
    if (!fgets(animal, sizeof(animal), stdin)) return 0;

    // Clean & normalize input
    trim_newline(color);  trim_spaces(color);   to_title_case(color);
    trim_newline(snack);  trim_spaces(snack);   to_title_case(snack);
    trim_newline(animal); trim_spaces(animal);  to_title_case(animal);

    // --- 1) The Color Snack ---
    char name1[MAX_OUT] = "The ";
    strcat(name1, color);            // "The " + Color
    strcat(name1, " ");
    strcat(name1, snack);            // + Snack

    // --- 2) The Color Animal ---
    char name2[MAX_OUT] = "The ";
    strcat(name2, color);
    strcat(name2, " ");
    strcat(name2, animal);

    // --- 3) Snack+Animal Combo ---
    // first 3 letters of snack + first 2 letters of animal + "s"
    // Use strncpy/strncat as required.
    char snackAnimalCore[16] = {0};         // enough for 3 + 2 + 's' + '\0'
    char temp[MAX_IN];

    // build lowercase/raw versions to safely slice, then Title Case result later
    strcpy(temp, snack);
    // remove spaces to make the combo tighter (optional flair)
    // (This is optional; remove this block if you want to keep spaces.)
    {
        char tmp2[MAX_IN]; size_t w = 0;
        for (size_t i = 0; temp[i]; ++i) if (!isspace((unsigned char)temp[i])) tmp2[w++] = temp[i];
        tmp2[w] = '\0';
        strcpy(temp, tmp2);
    }

    strncpy(snackAnimalCore, temp, 3);               // first 3 of snack (or fewer)
    snackAnimalCore[3] = '\0';                       // ensure termination

    strcpy(temp, animal);
    {
        char tmp2[MAX_IN]; size_t w = 0;
        for (size_t i = 0; temp[i]; ++i) if (!isspace((unsigned char)temp[i])) tmp2[w++] = temp[i];
        tmp2[w] = '\0';
        strcpy(temp, tmp2);
    }

    char firstTwo[3] = {0};
    strncpy(firstTwo, temp, 2);                      // first 2 of animal
    firstTwo[2] = '\0';

    strncat(snackAnimalCore, firstTwo, 2);
    strncat(snackAnimalCore, "s", 1);

    // Make the combined token title-cased as a single “word”
    to_title_case(snackAnimalCore);

    char name3[MAX_OUT] = "The ";
    strcat(name3, snackAnimalCore);

    // Dramatic printing
    printf("\n  Presenting ... %s!\n", name1);
    printf("  Tonight only ... %s!\n", name2);
    printf("  Get ready for ... %s!\n", name3);

    // --- Optional Challenge 1: Cheesy Easter Egg ---
    // case-insensitive search for "cheese" using our portable strcasestr
    if (strcasestr_portable(snack, "Cheese") != NULL) {
        char bonus[MAX_OUT] = "The Cheesy ";
        strcat(bonus, animal);
        printf("\n  Bonus band name unlocked:\n  %s!\n", bonus);
    }

    return 0;
}
