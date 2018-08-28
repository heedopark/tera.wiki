Welcome to the tera wiki!

* QnA
   * DMA data width (18.08.22)
      * 32bit bus, 

* PIN
   * A0 ~ A12  8K
   * D0 ~ D15  16bit
   * CPU IO (1 ~ 5)
   
* Controll
   * /OE_OUT
   * /RW_OUT
   * /CE_OUT
   * /BUSY_OUT
   * /INT_OUT
   * START+, START-
   * TLD_CLK+, TLD_CLK-
   * TLD_VALID+, TLD_VALID-
   
* ADC
   * ADC_D0-, ADC_D0+ from 49, 50
      * ADC_D0 ~ ADC_D6 from 49, 50 to 61, 62
      * ADC_D7 ~ ADC_D10 from 65, 66 to 74, 75 : ADC_CLO-/+ for 67, 68
      * ADC_D11 ~ ADC_D15 from 77, 78 to 85, 86
   * Buffer Control
      * N_EN for ADC_D0 ~ ADC_D15
      * N_EN1 fir ADC_CLO, TLD_VALID
* ETC
   * GPIO84, GPIO72 - 4.7K Output
   * GPIO0 for LED(D3)
   * GPIO1 for LED(D4)
   