# The principles of separation Model / Implementation Kevoree

One of the main principles of the model Kevoree is the clear separation between the component model and the implementation.

**Why impose such separation?** Because even we had to based on a language and a virtual machine to run the platform, we do not want to restrict the concepts of component model due to restriction of the host language.
This is even more motivated by the fact that Kevoree wants to be language agnostic and can be mapped to languages ​​that can be less / more expressive. The mapping of concepts of components definition language must then be by done the Kevoree compiler and do not be directly aligned at the declaration time.

**Following this principle we claim that components definition should not be align directly to Java interfaces.**


Separation Interface 
      A posteriori alignement interface
              Aligenemement parametre
              Sous typage ex : duck typing

      Possibilité de declere plusieurs ports de la même interface

      Possibilité de mapper plusieurs port & interface different sur des methods communes 
            Sortes de polymorphismes au niveau component

      Pas de dépendance direct entre interface
          Développement séparé








