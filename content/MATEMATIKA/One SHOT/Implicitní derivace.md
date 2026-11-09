#derivace 

> Derivace obou os v jedné rovnici

$x^3+y^3 = 8$ a chceme $\frac{dy}{dx}$
Rozdělíme na $$\frac{d}{dx} x^3 + \frac{d}{dx} y^3 = \frac{d}{dx} 8$$
$$3x^2 + \frac{dy}{dx} 3y^2 =0$$
> U toho kroku se zastavíme. Mějmě vzorec $y^n$ z kterého chceme udělat derivaci. Derivace bude $n\cdot y^{n-1}\cdot y'$

Z toho víme 
$$\frac{dy}{dx} 3y^2= - 3x^2 $$
$$y' = -\frac{x^2}{y^2}$$
Z toho víme derivaci.
# Příklad
Těleso se hýbe po kružnici o poloměru 10 rychlostí v.
V bodě $[\sqrt{20}, \sqrt{80}]$ je $\frac{dx}{dt} 4$, najdi $\frac{dx}{dt}$ a rychlost v
Sestavíme si rovnici
$x^2 + y^2 = 100$, což lze zapsat jako $$x(t)^2 + y(t)^2 = 100$$
Derivujeme podle t
$$2x\cdot x' + 2y \cdot y' = 0$$
Dosadíme do rovnice
$$2\cdot \sqrt{20}\cdot 4 + 2 \sqrt{80} \cdot y' = 0$$
$$y' = -2$$
Víme tedy první část. Jdeme na druhou. Známe obě složky rychlosti, která je dána součtem těchto vektorů. $\sqrt{x'^2+y'^2} = v = \sqrt{16+4} \approx 4,47$

# Product rule
Pokud máme člen ve kterém je $xy$, např $.. + 2xy(x)+ ...$, použijeme product rule $(ab)'= a'b + b'a$
$\frac{d}{dx} 2xy(x) = 2y + 2xy'$
