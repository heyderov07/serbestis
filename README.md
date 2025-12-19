# serbestis
#include <stdio.h>
#include <string.h>

#define MAX 100

struct Telebe {
    int id;
    char ad[50];
    int yas;
    float ortalama;   // GPA
};

int main() {
    struct Telebe telebeler[MAX];
    int say = 0;
    int secim;

    while (1) {
        printf("\n--- Telebe Idareetme Sistemi ---\n");
        printf("1. Telebe elave et\n");
        printf("2. Telebeleri goster\n");
        printf("3. ID-e gore telebe axtar\n");
        printf("4. Cixis\n");
        printf("Seciminizi daxil edin: ");
        scanf("%d", &secim);

        if (secim == 1) {
            if (say >= MAX) {
                printf("Telebe siyahisi doludur!\n");
                continue;
            }

            printf("ID daxil edin: ");
            scanf("%d", &telebeler[say].id);

            printf("Ad daxil edin: ");
            scanf(" %[^\n]", telebeler[say].ad);

            printf("Yas daxil edin: ");
            scanf("%d", &telebeler[say].yas);

            printf("Ortalama (GPA) daxil edin: ");
            scanf("%f", &telebeler[say].ortalama);

            say++;
            printf("Telebe ugurla elave edildi!\n");
        }

        else if (secim == 2) {
            if (say == 0) {
                printf("Telebe tapilmadi.\n");
                continue;
            }

            for (int i = 0; i < say; i++) {
                printf("\nTelebe %d\n", i + 1);
                printf("ID: %d\n", telebeler[i].id);
                printf("Ad: %s\n", telebeler[i].ad);
                printf("Yas: %d\n", telebeler[i].yas);
                printf("Ortalama: %.2f\n", telebeler[i].ortalama);
            }
        }

        else if (secim == 3) {
            int axtarilanId, tapildi = 0;
            printf("Axtarilan telebenin ID-si: ");
            scanf("%d", &axtarilanId);

            for (int i = 0; i < say; i++) {
                if (telebeler[i].id == axtarilanId) {
                    printf("\nTelebe tapildi:\n");
                    printf("Ad: %s\n", telebeler[i].ad);
                    printf("Yas: %d\n", telebeler[i].yas);
                    printf("Ortalama: %.2f\n", telebeler[i].ortalama);
                    tapildi = 1;
                    break;
                }
            }

            if (!tapildi) {
                printf("Telebe tapilmadi.\n");
            }
        }

        else if (secim == 4) {
            printf("Proqramdan cixilir...\n");
            break;
        }

        else {
            printf("Yanlis secim! Yeniden cehd edin.\n");
        }
    }

    return 0;
}
