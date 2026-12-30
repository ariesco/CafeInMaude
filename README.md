CafeInMaude: A translation from CafeOBJ into Maude
==================================================

CafeInMaude is a tool to introduce CafeOBJ specifications into the Maude system. Please note
that the current version of CafeInMaude runs in Maude 3.4 (March 2024), please visit
the *previous versions* folder for Maude 2 versions (note older versions do not support most
of the features, like parallel execution).

This tool has the following features:
* Supports operators, predicates, equations, and transitions, and all their related
attributes.
* Supports open-close environments.
* Supports the predefined EQL and RWL modules.
* It provides the CafeInMaude Proof Assistant (CiMPA) for performing inductive proofs.
* It provides the CafeInMaude Proof Generator (CiMPG) for inferring proof scripts
from proof scores.
* It provides the CafeInMaude Proof Generator & Fixer-Upper (CiMPG+F) for generating
proofs.
* It supports multi-core computation.

The current translation has a number of limitations:
* Behavioral specifications are not supported.
* Importation between modules with loose and tight semantics are limited to
those supported by Maude.

Getting the tool
----------------

The code of 'CafeInMaude' is contained in a GIT repository on GitHub, whose URL is
https://github.com/ariesco/CafeInMaude. To get a copy of the repository you only
have to write in your Linux/MacOS console:

```
    $ git clone https://github.com/ariesco/CafeInMaude
```

This will create a CafeInMaude folder containing the source code of the tool as well as
several examples.

Using the tool
--------------

1. The tool is started by just loading the **CafeInMaude.maude** file into the Maude system:

```
    $ maude -allow-files src/cafeInMaude.maude
```

Once the tool is started, the **load** command can be used for loading files. For example, we can load
the 2-processes mutal exclusion protocol specification by typing:

```
    $ CafeInMaude> load ../examples/CCiMPG/2p-mutex/2p-mutex.cafe .
```

Likewise, we would load the proof related to this protocol with the following command:

```
    $ CafeInMaude> load ../examples/CCiMPG/2p-mutex/all_proofs.cafe .
```

Finally, we can set the file for storing proofs as follows:

```
    $ CafeInMaude> set-output ../examples/CCiMPG/2p-mutex/2p-proof.cafe .
```

Because CiMPG+F supports parallel execution, we need to set the number of cores that
will be used for parallel computation by:

```
    $ CafeInMaude> set-cores 4 .
```

Because the open-close environments are named as **inv1** in the proofs, we can infer
the proof using:

```
    $ CafeInMaude> :infer-proof inv1 .
```

The proof can be stored in an external file by typing:

```
    $ CafeInMaude> :save-proof .
```

This proof can be loaded using:

```
    $ CafeInMaude> load ../examples/CCiMPG/2p-mutex/2p-proof.cafe .
```

In general, the examples in the **CCIMPG** folder provide a **commands_cimpg.cafe** file with the
commands required to run the example using proof scores. For example, the **2p-mutex** folder contains a
**commands_cimpg.cafe** file that can be loaded as follows:

```
    $ CafeInMaude> load ../examples/CCiMPG/2p-mutex/commands_cimpg.cafe .
```

Likewise, we include a **commands_generate.cafe** file with the commands for running the example and inferring
the proof without proof scores. For example, the **2p-mutex** folder contains a
**commands_generate.cafe** file that can be loaded as follows:

```
    $ CafeInMaude> load ../examples/CCiMPG/2p-mutex/commands_generate.cafe .
```

These files contain the commands for loading the modules, generating the proof, saving, and loading it,
explained above.

General commands
----------------

The following commands can be used for any tool:
* **load PATH .**. This command executes the input stored in the file located at **PATH**.
* **set-cores N .**. This command indicates that **N** processes can be used for concurrent computation.
* **set-output PATH .**. This command sets **PATH** as the default output.
* **:save-proof .**. This command stores the current proof in the text file previously indicated by means of
**set-output**.

The CafeInMaude Proof Assistant (CiMPA)
---------------------------------------

The CafeInMaude Proof Assistant allows users to prove properties on their CafeOBJ
specifications. The available commands, that must be used inside open-close
environments, are:
* **:goal(EqS)**. This command introduces a new goal composed of the equations in
**EqS**. When this command is used the previous proof is deleted.
* **:ind on (V)**. This command indicates that induction will be carried out on the
variable **V**.
* **:def LAB = :ctf{Eq}**. This command maps the label **LAB** to the equation **Eq**,
so it can be later used for case distinction.
* **:def LAB = :ctf[T]**. This command maps the label **LAB** to the term **T**, so
it can be later used for case distinction.
* **:apply(si)**. This command applies simultaneous induction on the variable V set with
command :ind to the current goal. Given the sort S of V, it generates as many new goals
as the numbers of constructors defined for S (including subsort relations) in the
current module.
* **:apply(tc)**. This command applies the theorem of constants to the current goal.
It generates as many new goals as sentences stated in the goal.
* **:apply(rd)**. This command reduces the current goal by means of equations. If all the
sentences in the goal are reduced to true then the goal is proven. This command
substitutes the current goal by a new one with the sentences reduced.
* **:apply(rd-)**. This command reduces the current goal by means of equations. If all the
sentences in the goal are reduced to true then the goal is proven. If the goal is not
proven the goal remains unchanged.
* **:apply(LAB)**. This command uses the equation or term associated to **LAB** for
case distinction in the current goal. If it is an equation it generates two new goals,
the first one stating the equation holds and the second one stating the equation does
not hold. If it is a term with sort S it generates as many new goals as constructors
are defined for S in the current module; each goal states that the term is equal to
a specific constructed term.
* **:imp[LAB] .**. This command takes the equation identified by the label **LAB**,
which must be defined in the current module and must have **true** as righthand side,
and generates a new goal where the lefthand side of the equation implies the former
goal.
* **:imp[LAB] by {V0 <- T0 ; ... Vn <- Tn} .**. This command takes the equation
identified by the label **LAB**, which must be defined in the current module and
must have **true** as righthand side, and generates a new goal where the lefthand
side of the equation, once each variable **Vi** is substituted by the term **Ti**,
implies the former goal.
* **:sel(G)**. This command selects the goal G as next one.
* **:postpone .**. This command postpones the current goal, so it will not be tried
again until the rest of goals has been dealt with.
* **:undo .**. This command undoes the last command that changed the proof
(for example, **:apply**, **:imp**, **:def**, **:sel**, **:ind on**, or
**:postpone**). It can be used repeatedly, and the undone commands are not saved
by **:save-proof**.
* **:show proof**. This command displays the current goals (that is, the leaves of
the proof tree). A goal is displayed with * if it has already been proved and with
**>** if it is the current one.
* **:desc .**. This command displays the current goal.
* **:desc proof**. This command depicts the complete proof tree.
A goal is displayed with * if it has already been proved and with
**>** if it is the current one.

The CafeInMaude Proof Generator (CiMPG) & the CafeInMaude Proof Generator & Upper-Fixer (CiMPG+F)
-------------------------------------------------------------------------------------------------

The CafeInMaude Proof Generator provides annotations for inferring proof scripts for
CiMPA from proof scores. These annotations are:
* **:id(LAB)**, which indicates that the proof scores is associated to the proof for
goal **LAB**.
* **:infer-proof LAB .**, which asks CiMPG to generate the proof script for goal **LAB** by
using the proof scores previously associated to this proof by means of **:id**.
* If some open-close environments are missing, then CiMPG+F is used.

CiMPG requires that:
* All open-close environments open the same module.
* All the reductions on these environments are related to the proof.

Checking equations that act as lemmas
-------------------------------------

Proof scores often include equations that are not definitions but properties assumed to
hold, written as equations so that proofs close. Their left-hand side contains a defined
(non-constructor) symbol below the top, e.g. `creator(M)`, so they never apply to concrete
terms and simulation does not reveal them; if one of them is false, a proof that uses it
proves nothing. The command

* **:check-eqs[T] .** or **:check-eqs[T] N .**, used inside an open-close environment,

looks for these equations and tests them on (at most **N**, by default 1000) states
reachable from the initial state **T**. Transitions (operators of the sort of **T** with an
argument of that sort), observers (operators with an argument of that sort and an equation
for **T**) and the values of their parameters (the constants of the module) are inferred from
the module, so the environment should declare a small concrete instance:

```
open NSLPK .
  ops a b : -> Prin .
  ops r0 r1 r2 : -> Rand .
  eq (a = b) = false . eq (a = intruder) = false . eq (b = intruder) = false .
  eq (r0 = r1) = false . eq (r0 = r2) = false . eq (r1 = r2) = false .
  :check-eqs[init] 4000 .
close
```

For each equation it reports either that no counterexample was found or an instance whose
condition holds and whose sides reduce to different values, together with the trace that
reaches the state; this can be checked with a single reduction. The command does not prove
anything: the absence of counterexamples only concerns the states explored. The file
**examples/CCiMPG/NSLPK2/check_eqs.cafe** contains the example above.

Refuting properties
-------------------

In an OTS every term built with the initial state and the transitions denotes a reachable
state, so a trace on which a property reduces to false proves that the property does not
hold. The command

* **:refute[T]{P} .** or **:refute[T]{P} N .**, used inside an open-close environment,

looks, among (at most **N**, by default 1000) states reachable from **T** by breadth-first
search, for one where the property **P** reduces to false. **P** has a variable of the sort of
**T** for the state; its other variables take values from the constants of the module and the
subterms of the state. Transitions and observers are inferred as in **:check-eqs**, so the
environment should declare a small concrete instance. If it finds a counterexample, it prints
the certificate: **P** instantiated with the trace, which reduces to false (this reduction is
checked before printing it). For example, **examples/CiMPG/TAS/refute.cafe** contains

```
open TAS .
  ops a b c : -> Pid .
  eq (a = b) = false . eq (a = c) = false . eq (b = c) = false .
  var S : Sys .
  vars I J : Pid .
  :refute[init]{ (pc(S, I) = cs and pc(S, J) = cs) implies I = J } .
  :refute[init]{ lock(S) = open } .
close
```

The first property has no counterexample; the second one is refuted by
`red lock(enter(init, a)) = open .`. The search is blind, so it may miss counterexamples that
need long traces, as attacks on security protocols usually do.

Using the MFE (discontinued)
----------------------------

The code here includes the last version of the translation integrated with the
Maude Formal Environment. The latest version of the MFE is available
[here](http://maude.lcc.uma.es/MFE/).

Using the MDDTCG (discontinued)
-------------------------------

The code here includes the last version of the Maude Declarative Debugger and
Test-Case Generator. More details are available
[here](http://maude.sip.ucm.es/debugging/) for the declarative debugger and
[here](http://maude.sip.ucm.es/testing/) for the test-case generator.

Acknowledgments
---------------

Research partially supported by Japanese projects *Kakenhi* 23220002 and 19H04082,
MICINN Spanish project *StrongSoft* (TIN2012-39391-C04-04), and
Comunidad de Madrid project *N-Greens* Software-CM (S2013/ICE-2731).
The certificate shows that the property fails in some model of the specification extended with
the declarations of the `open`. `:refute` warns when this may not be a model of the initial
(`mod!`) semantics: when the certificate uses constants that are neither constructors nor defined
by equations in sorts with constructors, and when the module has `owise` equations (they hold
only when the constants differ from the terms matched by the other equations). See
`examples/CiMPG/TAS/refute_warnings.cafe`.
