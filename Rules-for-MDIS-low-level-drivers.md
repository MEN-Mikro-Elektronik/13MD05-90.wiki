# Rules for MDIS low level drivers

## <MDIS_LLRule_0001> MDIS API Compliance

Each low level MDIS driver shall be compliant to the MDIS API.

## <MDIS_LLRule_0002> OS Independence

Each low level MDIS driver shall be completely OS independent.

## <MDIS_LLRule_0003> Architecture Support

Each low level MDIS driver shall support 32 and 64 bit architectures.

## <MDIS_LLRule_0004> Example Tools

Each low level MDIS driver shall have an example user tool, to show how to run the main functionality of the driver (xxx_simp). It shall be usable for simple functional tests (loopback of UART, setting/reading of GPIO...).

## <MDIS_LLRule_0005> Tool Usage

Each example user tool shall have a clear and complete command-line help with description of all parameters, the general function and an example usage.

## <MDIS_LLRule_0006> Revision Info

Each low level MDIS driver shall indicate the driver revision / GIT tag when modinfo is called under linux.
