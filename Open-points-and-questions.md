- We know how to achieve one star celestial alignment using the `530` command but we don't know if repeating the process several time with different stars would enhance the alignment or if only the last one would be taken into account
  - One solution might be to do a one star alignment, then a plate solving using a image taken where the Polaris stops and use the calculated coordinate as the input for a new `530` command. 

- The command `530` from [[Polaris protocol commands]] has a `num:1` parameter that should be the number of stars used for the alignment process, however only one star alignment is implemented in the phone app. What happen if we set the count to more than one ?

- When receiving `531@ret:<tracking_state>;#` from the Polaris what's the meaning of `tracking_state` value 2 and 3, when 0 mean stop tracking and 1 mean start tracking.