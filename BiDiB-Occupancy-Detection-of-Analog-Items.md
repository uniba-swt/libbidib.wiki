The GBM16T boards can detect whether their track outputs are being occupied by a DCC item (e.g., a digital locomotive) or by an analog item (e.g., a wagon or hand). When multiple DCC items are on the same track output, the connected GBM16T board will recognise and report them to the GBMboost Master. 


# Limitation: Analog Items on the Same Track Output Cannot be Distinguished

It is not possible for the GMB16T to distinguish between one or more analog items on the same track output. This is because analog items can only provide a resistive feedback to the GBM16T.


# Limitation: Analog Items May Become Lost

As soon as a DCC item occupies the same track output as an analog item, the analog item is no longer detected by the GBM16T. If the DCC item is removed from the track output before the analog item, then the removal of the DCC item and the presence of the analog item is detected and reported by the BiDiB boards. If the analog item is removed before the DCC item, then the removal of the analog item is not detected. Thus, there is no reliable method for detecting track outputs that are occupied simultaneously by DCC items and analog items. Only the DCC items are reliably detected and reported. This is summarised by the following sequence diagram.

```
   DCC item      Analog item       Track Output
(Address 0x01)                          | Free   
      |               |                 |
      |               *--Place--------->| Occupied (Address: null)  \ Mutually exclusive
      *--Place--------+---------------->| Occupied (Address: 0x01)  / states
      |               *--Remove-------->| Occupied (Address: 0x01)
      *--Remove-------+---------------->| Free
      |               |                 |
      |               |                 |
      |               |                 |
      |               *--Place--------->| Occupied (Address: null)
      *--Place--------+---------------->| Occupied (Address: 0x01)
      *--Remove-------+---------------->| Occupied (Address: null)
      |               *--Remove-------->| Free
      |               |                 |
```