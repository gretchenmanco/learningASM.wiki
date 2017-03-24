# Interrupt Notes

Interrupt will interrupt at any time based upon an input signal, but a subroutine must be called specifically.
-->hardware interrupt via sensors
-->polled IO uses too much computation time

Many Interrupt SOURCES for the PIC18Fxx2 

Recall:  ISR's are interrupt SERVICE routines i.e., it's the code to execute during the interrupt

PIC18 has two vectors: High and Low

Interrupts require special functions to service the events that cause them:
* ISRs must not have any parameters
* ISRs must not be called by the main code
* ISRs should not call other functions


The following occurs whenever an Interrupt is Triggered:
*  Program execution jumps to interrupt vector table containing address of interrupt service routine (ISR)
*  Jumps to ISR
* ISR saves current processor state (i.e. contents of any registers which the ISR will modify such as WREG or STATUS)
* Service the interrupt
*  Restore the context
* Return to main program


Necc instruction:   ei();     // This is like flipping the master switch to enable interrupt!!


[utilizing C for our interrupt examples]
