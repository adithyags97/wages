/* Wage Khata backend: all wage checks and calculations, written in C */
#define EXPORT __attribute__((visibility("default")))

static double totalDue = 0, totalPaid = 0, totalFull = 0, totalCut = 0, totalOt = 0;

/* Rounds money to 2 decimals (paise), so the totals always add up */
static double paise(double x) { return (long long)(x * 100 + 0.5) / 100.0; }

/* 1 if the entry is acceptable, 0 if not */
EXPORT int isValid(double wage, double rate, double day, double hours, double ot, double paid) {
    return wage > 0 && rate >= 0 && day >= 1 && day <= 31 && day == (int)day &&
           hours >= 0 && hours <= 8 && ot >= 0 && ot <= 16 && paid >= 0 &&
           (hours > 0 || ot == 0);   /* no overtime on an absent day */
}

/* Salary cut for absence (0 hours) or for working less than 8 hours */
EXPORT double deduction(double wage, double hours) {
    return paise(wage * (8 - hours) / 8);
}

/* Money earned for one day = daily wage - cut + overtime */
EXPORT double expectedPay(double wage, double rate, double hours, double ot) {
    return paise(wage) - deduction(wage, hours) + paise(rate * ot);
}

EXPORT void resetTotals(void) { totalDue = totalPaid = totalFull = totalCut = totalOt = 0; }

EXPORT void addDay(double wage, double rate, double hours, double ot, double paid) {
    totalDue += expectedPay(wage, rate, hours, ot);
    totalPaid += paid;
    totalFull += paise(wage);
    totalCut += deduction(wage, hours);
    totalOt += paise(rate * ot);
}

EXPORT double getDue(void)     { return totalDue; }
EXPORT double getPaid(void)    { return totalPaid; }
EXPORT double getBalance(void) { return totalDue - totalPaid; }
EXPORT double getFull(void)    { return totalFull; }
EXPORT double getCut(void)     { return totalCut; }
EXPORT double getOt(void)      { return totalOt; }
