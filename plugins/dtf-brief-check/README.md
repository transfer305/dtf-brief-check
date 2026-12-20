# DTF Brief Check

Check how many prints to order and what to confirm before sending artwork to a printer. Describe the job in English or Spanish. You get a count for each placement, a separate count for any finished sheets and a short list of questions for the printer. You can use the result with any supplier.

## Try it with a print job

**Check a supplier’s count**

> Eight cotton polos get a front crest. Six players need backs. The two coaches haven’t decided. My quote says 16 transfers. Should I confirm?

Eight fronts plus six backs gives 14 confirmed transfers. Sixteen assumes both coaches want backs. If only one does, the order changes to eight fronts and seven backs for a total of 15.

**Comprueba si caben los diseños**

> Necesito tres hojas idénticas. En cada una van dos cuadrados de 12 pulgadas por lado, con 0.25 pulgadas de separación. El área útil es de 24.5 × 12 pulgadas. ¿Cuánto espacio queda?

En total son seis estampados. Cada fila ocupa 24.25 pulgadas de ancho. Quedan 0.25 pulgadas a lo ancho y nada a lo largo. Confirma los márgenes antes de exportar el archivo.

**Measure a logo inside a wider canvas**

> My artwork is 3,000 pixels wide, but the visible logo spans 2,700 pixels. If the entire canvas prints at 12 inches, how wide will the logo be?

The visible logo will be 10.8 inches wide. The scale is 250 pixels per inch. If you need a 12-inch logo, confirm the visible bounds with the printer.

## Using the result

Correct a quantity by naming its placement and the new count. If the totals seem too high, check whether the original number was per sheet or for the whole order. If a unit or surface is missing, supply it before relying on the result. A printer must check the artwork, spacing and production requirements.

This text-only skill uses the measurements and counts you type. It has no external tools or automated transfers, requires no printer account and stores no job records of its own. Claude’s data settings apply. Use generic artwork labels and omit customer details. The skill cannot inspect artwork, approve production or place an order.

For an editable copy, [Transfer305 Job Briefs](https://briefs.transfer305.com/) and its [Spanish version](https://briefs.transfer305.com/?lang=es) are optional. Enter details manually. Transfer305 sells printed transfers. [Worksheet privacy](https://briefs.transfer305.com/privacy) · [Help and issue reporting](https://briefs.transfer305.com/support)

## Install in Claude Code

```text
/plugin install dtf-brief-check --marketplace transfer305/dtf-brief-check#claude-v1.1.0
```

## License

The skill, documentation and plugin metadata are available under [MIT-0](https://spdx.org/licenses/MIT-0.html). Transfer305 retains rights to its logo and trademarks. The license does not grant use of those brand assets.
