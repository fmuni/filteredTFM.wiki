Interphase closures
==

Description
--

Interphase closures are used to represent interaction between different phase fields.
Specifically momentum and heat transfer (drag and heat transfer coefficient).

Syntax
--

They are specified in [phasePropertiesDict](phasePropertiesDict) as:

* __drag__: sub-dictionay for the drag coefficient.
 * __microscopicDragLaw__: sub-dictionary for the microscopic closure.
 * __heterogeneousCorrection__: sub-dictionary for the heterogeneous correction.


* __heatTransfer__: sub-dictionay for the heat transfer coefficient.
 * __microscopicNusselt__: sub-dictionary for the microscopic closure.
 * __heterogeneousCorrection__: sub-dictionary for the heterogeneous correction.

Examples
--
```
drag
{
       microscopicDragLaw
       {
        type            GidaspowErgunWenYu;
        residualRe      1e-3;
       }

       heterogeneousCorrection
       {
        type        SchneiderbauerPirker;
       }

}


heatTransfer
{
      microscopicNusselt
      {
        type            RanzMarshall;
        residualAlpha   1e-3;
      }

      heterogeneousCorrection
      {
       type        none;
      }

}
```
Available interphase closures

| drag microscopic | drag heterogeneous correction | Nusselt microscopic | Nusselt heterogeneous correction |
|:-- |:-- |:-- |:-- |
| [Ergun](Ergun)  | [homogeneous](homo)  | [RanzMarshall](RM)| [homogeneous](homo) |
| [Gibilaro](Gibilaro)  | [Cloete](Cloete)  | [Spherical](Spherical) |
| [GidaspowErgunWenYu](GidaspowErgunWenYu)  | [Igci](Igci) ||
| [GidaspowSchillerNaumann](GidaspowSchillerNaumann)  | [Milioli](Milioli) ||
| [IshiiZuber](IshiiZuber)  | [SchneiderbauerPirker](SP)  ||
| [Lain](Lain)  |  ||
| [SchillerNaumann](SchillerNaumann)  |||
| [SyamlalOBrien](SyamlalOBrien)  |||
| [WenYu](WenYu)  |||

Back to [Home](Home).
