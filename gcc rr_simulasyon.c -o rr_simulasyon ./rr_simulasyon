# isletim-sistemleri-rr-simulasyon
/* Round Robin CPU Cizelgeleme Simulasyonu (UYB207 Isletim Sistemleri) */
#include <stdio.h>
#include <string.h>

#define N 4
#define QUANTUM 3
#define MAX_GANTT 64

typedef struct {
    char ad[4];
    int gelis, sure, kalan, bitis;
} Surec;

int main(void) {
    Surec p[N] = {
        {"P1", 0, 7, 7, 0}, {"P2", 1, 4, 4, 0},
        {"P3", 2, 5, 5, 0}, {"P4", 4, 2, 2, 0}
    };
    int kuyruk[256], bas = 0, son = 0;     /* hazir kuyrugu (dairesel kullanim yok, yeterli boyut) */
    int girdi[N] = {0};                    /* kuyruga alindi mi */
    int gantt_id[MAX_GANTT], gantt_bas[MAX_GANTT], gantt_son[MAX_GANTT], g = 0;
    int t = 0, biten = 0;

    while (biten < N) {
        for (int i = 0; i < N; i++)
            if (!girdi[i] && p[i].gelis <= t) { kuyruk[son++] = i; girdi[i] = 1; }
        if (bas == son) { t++; continue; } /* CPU bosta */

        int i = kuyruk[bas++];
        int calisma = p[i].kalan < QUANTUM ? p[i].kalan : QUANTUM;
        gantt_id[g] = i; gantt_bas[g] = t; gantt_son[g] = t + calisma; g++;
        t += calisma;
        p[i].kalan -= calisma;

        for (int k = 0; k < N; k++)        /* calisirken gelenleri once kuyruga al */
            if (!girdi[k] && p[k].gelis <= t) { kuyruk[son++] = k; girdi[k] = 1; }
        if (p[i].kalan > 0) kuyruk[son++] = i;
        else { p[i].bitis = t; biten++; }
    }

    printf("=== Round Robin CPU Çizelgeleme (Quantum = %d) ===\n\n", QUANTUM);
    printf("Gantt Şeması:\n");
    for (int k = 0; k < g; k++) printf("| %s ", p[gantt_id[k]].ad);
    printf("|\n%-5d", gantt_bas[0]);
    for (int k = 0; k < g; k++) printf("%-5d", gantt_son[k]);

    printf("\n\nSüreç  Geliş  CPU  Bitiş  Dönüş  Bekleme\n");
    double tb = 0, td = 0;
    for (int i = 0; i < N; i++) {
        int donus = p[i].bitis - p[i].gelis;
        int bekleme = donus - p[i].sure;
        td += donus; tb += bekleme;
        printf("%-6s %-6d %-4d %-6d %-6d %d\n",
               p[i].ad, p[i].gelis, p[i].sure, p[i].bitis, donus, bekleme);
    }
    printf("\nOrtalama bekleme süresi : %.2f\n", tb / N);
    printf("Ortalama dönüş süresi   : %.2f\n", td / N);
    return 0;
}
