
#include <stdio.h>

int main() {
    int a, b, c, r;

    printf("Entrez trois nombres : ");
    scanf("%d %d %d", &a, &b, &c);

    while (b != 0) { r = a % b; a = b; b = r; }

    printf("Le PGCD de a et b est : %d\n", a);

    while (c != 0) { r = a % c; a = c; c = r; }

    printf("Le PGCD de a, b et c est : %d\n", a);

    return 0;
}
