# DEC-JK-005 · One line per item that needs review

A disagreement with the human and a position flip can be the same item.
List both reasons beside the original and normalized votes. A missing run gets
a null in JSON. It supplies no evidence of a change in preference. A row
without a label is a malformed CSV record. Omit the row to record absence.

The gold comparison starts from the reference rows. Retests and position
swaps start from the first judge run. Expose first-run items without gold
without altering any denominator. The optional report carries raw labels and
identifiers, so leave it out unless the caller requests it.
