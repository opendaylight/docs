==================================
2026.09 Manganese Platform Upgrade
==================================

This document describes the steps to help users upgrade from Chromium
to Manganese platform. Refer to `Managed Release Integration (MRI)
project <https://git.opendaylight.org/gerrit/q/topic:manganese-mri>`_
upgrade patches for more information and hints for solutions to common
problems not explicitly listed here.

.. contents:: Contents

Preparation
-----------

JDK 21 Version
^^^^^^^^^^^^^^
2026.09 Manganese requires Java 21 at build time and runtime.
Make sure to install JDK 21 corresponding to at least ``openjdk-21.0.8``,
and that the ``JAVA_HOME`` environment variable points to the JDK directory.

Version Bump
^^^^^^^^^^^^
Update the platform dependency versions with
`bump-odl-version <https://github.com/skitt/odl-tools/blob/master/bump-odl-version>`_
or edit the version references directly.

1. Update the odlparent version from 14.3.7 to 15.0.2. There should
   not be any reference to **org.opendaylight.odlparent**, except
   for 15.0.2. This includes custom ``feature.xml`` templates
   (``src/main/feature/feature.xml``), the version range should
   be "[15,16)".

 .. code-block:: shell

  bump-odl-version odlparent 14.3.7 15.0.2

2. Update the direct yangtools version references from 15.1.5 to 16.1.0.
   There should not be any reference to **org.opendaylight.yangtools**,
   except for 16.1.0. This includes custom ``feature.xml`` templates
   (``src/main/feature/feature.xml``), the version range should
   be "[16,17)" instead of "[15,16)".

 .. code-block:: shell

  bump-odl-version yangtools 15.1.5 16.1.0

3. Update the MD-SAL version from 16.0.6 to 17.0.2. There should not be
   any reference to **org.opendaylight.mdsal**, except for 17.0.2.

 .. code-block:: shell

  bump-odl-version mdsal 16.0.6 17.0.2

4. Update the Controller version from 13.0.5 to 14.0.4. There should not be
   any reference to **org.opendaylight.controller**, except for 14.0.4.

 .. code-block:: shell

  bump-odl-version controller 13.0.5 14.0.4

5. Update the InfraUtils version from 7.1.14 to 8.0.3. There should not be
   any reference to **org.opendaylight.infrautils**, except for 8.0.3.

 .. code-block:: shell

  bump-odl-version infrautils 7.1.14 8.0.3

6. Update the AAA version from 0.23.5 to 0.24.4. There should not be
   any reference to **org.opendaylight.aaa**, except for 0.24.4.

 .. code-block:: shell

  bump-odl-version aaa 0.23.5 0.24.4

7. Update the NETCONF version from 11.0.2 to 12.0.2. There should not be
   any reference to **org.opendaylight.netconf**, except for 12.0.2.

 .. code-block:: shell

  bump-odl-version netconf 11.0.2 12.0.2

8. Update the IETF version from 2.0.6 to 3.0.1. There should not be
   any reference to **org.opendaylight.ietf**, except for 3.0.1.

 .. code-block:: shell

  bump-odl-version ietf 2.0.6 3.0.1

9. Update the gNMI version from 3.0.1 to 4.0.0. There should not be
   any reference to **org.opendaylight.gnmi**, except for 4.0.0.

 .. code-block:: shell

  bump-odl-version gnmi 3.0.1 4.0.0

10. Update the BGP-PCEP version from 2.0.2 to 3.0.0. There should not be
    any reference to **org.opendaylight.bgpcep**, except for 3.0.0.

 .. code-block:: shell

  bump-odl-version bgpcep 2.0.2 3.0.0

Install Dependent Projects
^^^^^^^^^^^^^^^^^^^^^^^^^^
Use the released versions above when building against Manganese.
To test a dependent project's upgrade changes before they are released,
pull and install the respective
`manganese-mri <https://git.opendaylight.org/gerrit/q/topic:manganese-mri>`_
changes for any dependent project.

Perform the following steps to save time when locally installing
any dependent project:

* For quick install:

 .. code-block:: shell

  mvn -Pq clean install

* If previously installed, go offline and/or use the
  no-snapshot-update option.

 .. code-block:: shell

  mvn -Pq -o -nsu clean install

Upgrade the ODL Parent
-----------------------
The following sub-section describes how to upgrade to
the ODL Parent version 15. Refer to the `ODL Parent Release Notes
<https://github.com/opendaylight/odlparent/blob/master/docs/NEWS.rst#version-1502>`_
for more information.

Features
^^^^^^^^
Any version range referencing version of ODL Parent must be “[15,16)” for ODL Parent 15.

 .. code-block:: xml

   <feature name="odl-infrautils-utils">
       <feature version="[15,16)">odl-guava</feature>
   </feature>

ODL Parent Impacts
------------------
Check for explicit dependency and plugin versions in child POMs and align
them with the versions managed by ODL Parent 15.0.2. The managed JUnit BOM
moves from 5.14.4 to 6.1.3 and Logback from 1.5.38 to 1.6.3.
ODL Parent also drops dependency management for ``checker-qual`` and
``stax-utils``. If your project still uses either artifact, declare its
version explicitly or manage it in your own POM. See the
`ODL Parent changes since 14.3.7
<https://github.com/opendaylight/odlparent/compare/v14.3.7...v15.0.2>`__.

InfraUtils Impacts
------------------

Update hard-coded InfraUtils Karaf feature ranges from ``[7,8)`` to
``[8,9)`` when moving to InfraUtils 8.0.3.

YANG Tools Impacts
------------------

Required changes for YANG Tools 16.x
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Remove legacy binding identifiers
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

YANG Tools 16 removes ``InstanceIdentifier`` and
``KeyedInstanceIdentifier`` from ``org.opendaylight.yangtools.yang.binding``.
Use ``DataObjectIdentifier`` for exact paths and ``DataObjectReference``
for paths that may contain wildcards. Update imports and path builders,
and regenerate binding classes with the new YANG Tools version. See
`the identifier removal <https://github.com/opendaylight/yangtools/commit/1cb5e392a3>`__.

Replace UnknownSchemaNode
~~~~~~~~~~~~~~~~~~~~~~~~~

`YANGTOOLS-1771 <https://lf-opendaylight.atlassian.net/browse/YANGTOOLS-1771>`__
removed ``UnknownSchemaNode``, ``DocumentedNode.getUnknownSchemaNodes()``,
and ``UnknownEffectiveStatement``. Look up supported extensions on the
parent's effective statement using the extension's concrete type, for
example ``findFirstEffectiveSubstatement(AnnotationEffectiveStatement.class)``.
For unrecognized extensions, inspect
``org.opendaylight.yangtools.yang.model.api.meta.UnrecognizedEffectiveStatement``.
To identify extensions generically, check
``substatement.statementDefinition().isExtension()``. See
`the migrated extension tests <https://github.com/opendaylight/yangtools/commit/aae9e8661b>`__
for examples.

Remove DefaultDynamicBindingDataCodec
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``DefaultDynamicBindingDataCodec`` has been removed - it was a mere
forwarding wrapper around ``BindingCodecContext``. If you already build a
``BindingCodecContext`` for the same ``BindingRuntimeContext``, reuse it
directly instead of constructing a second codec: ``BindingCodecContext``
implements ``DynamicBindingDataCodec``, so any API that used to expose
``DefaultDynamicBindingDataCodec`` can expose ``DynamicBindingDataCodec``
instead.

.. code-block:: java

   // before
   this.bindingCodecTreeFactory = new DefaultDynamicBindingDataCodec(bindingRuntimeContext);
   final BindingCodecContext bindingCodecContext = new BindingCodecContext(bindingRuntimeContext);

   // after
   final BindingCodecContext bindingCodecContext = new BindingCodecContext(bindingRuntimeContext);
   this.bindingCodecTreeFactory = bindingCodecContext;

See `commit 1d78f153 <https://github.com/opendaylight/yangtools/commit/1d78f153ea17f341f3869289d79599f0bcf7b76f>`__.

Optional migration to effective statements
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Use ``DeclaredStatement`` and ``EffectiveStatement`` to inspect
parsed YANG in new code. Existing code can migrate incrementally.
Accessors such as ``Module.getRpcs()``, ``Module.getNotifications()``
and ``ModuleLike.getAugmentations()`` still return legacy model types.
Use the compatibility methods where a public API requires one of those
types.

YANG Tools 16.1.0 marks the following legacy APIs as deprecated.

- ``AddedByUsesAware`` has been deprecated for removal since 7.0.9.
  Inspect the parent's ``UsesEffectiveStatement`` substatements to
  find grouping references.
- ``CopyableNode`` has been deprecated since 8.0.0. For callers that
  still need the legacy boolean flags, call ``isAugmenting()`` and
  ``isAddedByUses()`` on ``DataSchemaNode``. The latter is inherited
  from the deprecated ``AddedByUsesAware``.
- ``DataSchemaNode.isConfiguration()`` is deprecated for removal.
  Use ``effectiveConfig()``, which returns an empty optional when
  configuration does not apply. Use ``.orElse(Boolean.TRUE)`` if you
  need the fallback used by ``isConfiguration()``.

The following patterns are optional for the Manganese upgrade.

Key vocabulary:

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Type
     - Purpose
   * - ``EffectiveStatement<A, D>``
     - Base type for every effective statement. ``argument()`` returns the
       statement's argument. With a static type of
       ``EffectiveStatement<?, ?>``, the result is typed as ``Object``.
       Also exposes generic
       substatement search (``findFirstEffectiveSubstatement()``,
       ``findFirstEffectiveSubstatementArgument()``,
       ``filterEffectiveStatements()``, ``collectEffectiveSubstatements()``)
       that works uniformly across every statement kind - see pattern 6.
   * - ``SchemaTreeEffectiveStatement<D>``
     - Sealed interface implemented by every effective statement that is a
       schema-tree node (``RpcEffectiveStatement``,
       ``NotificationEffectiveStatement``, ``ActionEffectiveStatement``,
       ``ChoiceEffectiveStatement``, ``CaseEffectiveStatement``, and (via
       ``DataTreeEffectiveStatement``) every ``DataSchemaNode``-equivalent).
       Use ``SchemaTreeEffectiveStatement<?>`` or a more specific
       type for fields and parameters whose ``argument()`` must return
       a ``QName``. This replaces ``SchemaNode.getQName()`` and avoids casts.
   * - ``EffectiveStatementEquivalent<E>``
     - Implemented by old-model types that still wrap an effective
       statement internally (e.g. ``RpcDefinition``,
       ``NotificationDefinition``, ``Module``). ``asEffectiveStatement()``
       gives you the ``E`` (e.g. ``RpcEffectiveStatement``) without
       re-parsing anything. Some old-model types are *guaranteed* to
       implement this via a marker mixin - see ``DocumentedNode.Mixin``
       below and pattern 7.
   * - ``DocumentedNode.Mixin<E>``
     - One of several marker mixins (alongside ``DataNodeContainer.Mixin``,
       ``ActionNodeContainer.Mixin``, ``NotificationNodeContainer.Mixin``,
       and others) that extend ``EffectiveStatementEquivalent<E>`` and are
       implemented by nearly every concrete old-model definition interface
       (``Module``, ``Submodule``, ``RpcDefinition``, every schema-tree
       node interface, and so on). In practice this means
       ``asEffectiveStatement()`` is *always* available on any of them -
       see pattern 7.
   * - ``DataCompat<A, D>`` / ``DataSchemaCompat<A, D>``
     - The bridge in the *other* direction (``@since 15.0.0``).
       ``DataSchemaCompat`` is implemented by effective statements that can
       still be viewed as a legacy ``DataSchemaNode`` via
       ``toDataSchemaNode()``; ``DataCompat`` extends it and adds
       ``toDataNodeContainer()`` for statements that are also old-model
       containers. Useful as an escape hatch when a caller you don't
       control (yet) still needs the old type - but check pattern 9 before
       assuming you need it at every call site that compiles with it.

.. rubric:: 1. Replace ``getQName()`` with ``argument()``

.. code-block:: java

   // before
   QName qname = rpcDefinition.getQName();

   // after
   SchemaTreeEffectiveStatement<?> statement = rpcDefinition.asEffectiveStatement();
   QName qname = statement.argument();

.. rubric:: 2. Bridge a collection of old-model types to their EffectiveStatement view

Where an accessor still returns a ``Collection`` of old-model objects
(because it hasn't moved yet), don't add a ``SchemaNode`` bound to your own
helper method - accept ``EffectiveStatementEquivalent`` instead and bridge
element by element:

.. code-block:: java

   // before: bound to SchemaNode
   private static <T extends SchemaNode> Optional<T> findDefinition(
           QName qname, Collection<T> nodes) {
       return nodes.stream()
           .filter(node -> node.getQName().getLocalName().equals(qname.getLocalName()))
           .findFirst();
   }

   // after: bound to the schema-tree EffectiveStatement, bridged via
   // EffectiveStatementEquivalent - works for any schema-tree definition,
   // not just the ones that happen to still be SchemaNode
   private static <E extends SchemaTreeEffectiveStatement<?>> Optional<E> findDefinition(
           QName qname, Collection<? extends EffectiveStatementEquivalent<E>> nodes) {
       return nodes.stream()
           .map(EffectiveStatementEquivalent::asEffectiveStatement)
           .filter(stmt -> stmt.argument().getLocalName().equals(qname.getLocalName()))
           .findFirst();
   }

.. rubric:: 3. Get to an rpc's input/output

.. code-block:: java

   // before
   QName inputQName = rpcDefinition.getInput().getQName();
   QName outputQName = rpcDefinition.getOutput().getQName();

   // after
   QName inputQName = rpcEffectiveStatement.inputStatement().argument();
   QName outputQName = rpcEffectiveStatement.outputStatement().argument();

.. rubric:: 4. Escape hatch for callers you don't control yet

If you need to hand a result to code that still expects the old model
(and migrating that code is out of scope right now), use ``DataCompat``
instead of reimplementing a bridge:

.. code-block:: java

   NotificationDefinition legacyView = notificationEffectiveStatement.toDataNodeContainer();

.. rubric:: 5. Walk the schema tree uniformly

Old-model tree-walks typically chain ``instanceof`` checks against several
unrelated interfaces (``DataSchemaNode``, ``ActionNodeContainer``,
``DataNodeContainer``, ``ChoiceSchemaNode``, ``CaseSchemaNode``, ...), each
with its own accessor (``getChildNodes()``, ``getActions()``,
``getCases()``, ...). ``SchemaTreeAwareEffectiveStatement`` replaces all of
that with one method, ``schemaTreeNodes()``, implemented uniformly by every
statement that can contain a schema-tree child (containers, lists, choices,
cases, modules, and the schema-tree statements themselves where they can
nest, e.g. an action's input/output). A generic recursive walk collapses to:

.. code-block:: java

   // before: one instanceof branch per old-model container interface
   private void findAction(DataSchemaNode node, Builder<Absolute, ActionDefinition> builder, Deque<QName> path) {
       if (node instanceof ActionNodeContainer) {
           for (ActionDefinition action : ((ActionNodeContainer) node).getActions()) {
               path.addLast(action.getQName());
               builder.put(Absolute.of(List.copyOf(path)), action);
               path.removeLast();
           }
       }
       if (node instanceof DataNodeContainer) {
           for (DataSchemaNode child : ((DataNodeContainer) node).getChildNodes()) {
               path.addLast(child.getQName());
               findAction(child, builder, path);
               path.removeLast();
           }
       } else if (node instanceof ChoiceSchemaNode) {
           for (CaseSchemaNode caze : ((ChoiceSchemaNode) node).getCases()) {
               path.addLast(caze.getQName());
               findAction(caze, builder, path);
               path.removeLast();
           }
       }
   }

   // after: one method, one recursive case
   private void findAction(SchemaTreeAwareEffectiveStatement<?, ?> parent,
           Builder<Absolute, ActionEffectiveStatement> builder, Deque<QName> path) {
       for (SchemaTreeEffectiveStatement<?> child : parent.schemaTreeNodes()) {
           path.addLast(child.argument());
           if (child instanceof ActionEffectiveStatement action) {
               builder.put(Absolute.of(List.copyOf(path)), action);
           } else if (child instanceof SchemaTreeAwareEffectiveStatement<?, ?> aware) {
               findAction(aware, builder, path);
           }
           path.removeLast();
       }
   }

The walk needs a root to start from. ``EffectiveModelContext`` exposes
``getModuleStatements()`` directly as a ``Map<QNameModule,
ModuleEffectiveStatement>``, so no bridging through ``Module`` is needed
to get there:

.. code-block:: java

   for (ModuleEffectiveStatement moduleStatement : effectiveModelContext.getModuleStatements().values()) {
       findAction(moduleStatement, builder, path);
   }

``ChoiceEffectiveStatement`` extends ``DataTreeAwareEffectiveStatement``,
which extends ``SchemaTreeAwareEffectiveStatement``. The recursive branch
already visits choices, so a separate choice branch after it is unreachable.

If multiple callers need filtered children, put ``dataChildren()`` and
``actionChildren()`` in one shared utility. Filter ``schemaTreeNodes()``
by the effective statement types each caller needs and return
``ActionEffectiveStatement`` from ``actionChildren()``.

Use ``SchemaInferenceStack`` when a traversal needs its current schema
position, for example to produce an ``Absolute`` path, resolve references,
or supply inference to a codec. Traverse an absolute schema path with
``enterSchemaTree()`` and leave each step with ``exit()``.
``enterDataTree()`` follows data-tree paths, which omit choice and case
steps and cannot enter RPCs, notifications or actions. Passing any of
those steps to ``enterDataTree()`` throws ``IllegalArgumentException``.
Use the traversal method that matches the path's semantics throughout the
walk. For a one-off lookup, use
``EffectiveModelContext.findSchemaTreeNode(SchemaNodeIdentifier)`` or
``ModuleEffectiveStatement.findSchemaTreeNode()`` when the module is known.

.. rubric:: 6. Prefer typed substatement accessors

Use typed accessors when available. The ``OptionalIn`` traits expose
``keyStatement()``, ``minElementsStatement()``, ``maxElementsStatement()``,
``referenceStatement()`` and ``descriptionStatement()``. The
``MandatoryIn`` traits expose ``inputStatement()``, ``outputStatement()``
and ``typeStatement()``.

For statements without a typed accessor, such as ``status``, ``mandatory``,
``config``, ``when`` and ``must``, use the generic search methods on
``EffectiveStatement``.

.. code-block:: java

   Status status = statement.findFirstEffectiveSubstatementArgument(StatusEffectiveStatement.class)
           .orElse(Status.CURRENT);
   var mustStatements = statement.filterEffectiveStatements(MustEffectiveStatement.class);

Use ``MustEffectiveStatement`` for ``must`` filtering. Matching
``MustDefinition`` relies on the reference implementation also
implementing the legacy interface.

.. rubric:: 7. Don't re-guard what a type is documented to always provide

Many concrete legacy model interfaces guarantee
``asEffectiveStatement()`` through a mixin. For example, ``Module``,
``Submodule``, ``RpcDefinition``, ``NotificationDefinition``,
``ActionDefinition``, ``GroupingDefinition``, every schema-tree node
interface (``ContainerSchemaNode``, ``ListSchemaNode``,
``ChoiceSchemaNode``, ``CaseSchemaNode``, ``LeafSchemaNode``,
``LeafListSchemaNode``, ``AnydataSchemaNode``, ``AnyxmlSchemaNode``, and
so on), ``IdentitySchemaNode``, and several more each implement one of
several marker mixins (``DocumentedNode.Mixin``, ``DataNodeContainer.Mixin``,
``ActionNodeContainer.Mixin``, ``NotificationNodeContainer.Mixin``, and
others listed in the vocabulary above). Call ``asEffectiveStatement()``
directly on those types.

.. code-block:: java
   :force:

   // before: a defensive guard around something that can never actually be absent
   private static Collection<? extends RevisionStatement> revisionStatements(Module module) {
       if (module instanceof EffectiveStatementEquivalent<?> equivalent
               && equivalent.asEffectiveStatement() instanceof ModuleEffectiveStatement moduleStatement) {
           return Objects.requireNonNull(moduleStatement.declared()).revisionStatements();
       }
       return List.of();
   }

   // after: module.asEffectiveStatement() is unconditionally available
   private static Collection<? extends RevisionStatement> revisionStatements(Module module) {
       return Objects.requireNonNull(module.asEffectiveStatement().declared()).revisionStatements();
   }

Use a type check when the static type, such as ``DataSchemaNode`` or
``TypedDataSchemaNode``, does not guarantee ``asEffectiveStatement()``.

Never cast an effective statement to a legacy interface such as
``TypedDataSchemaNode``, ``MandatoryAware``, ``ElementCountConstraintAware``,
``DocumentedNode.WithStatus``, or ``ActionDefinition``. Those casts
depend on the reference implementation implementing both hierarchies.
``DataSchemaCompat`` provides an explicit bridge so the implementations
can evolve independently. For example, ``LeafEffectiveStatement.toDataSchemaNode()``
returns ``LeafSchemaNode`` and ``ListEffectiveStatement.toDataSchemaNode()``
returns ``ListSchemaNode``. When an input can be either a legacy node or
a compatible effective statement, use the same cases as
``XmlParserStream.coerceAsParent()``.

.. code-block:: java

   case DataSchemaNode data -> data;
   case DataSchemaCompat<?, ?> compat -> compat.toDataSchemaNode();

.. rubric:: 8. Bridge where a legacy API is required

- **Effective configuration.** YANG Tools 16.1.0 exposes inherited
  configuration through ``DataSchemaNode.effectiveConfig()``. Use
  ``toDataSchemaNode().effectiveConfig()`` for this value. Looking up
  ``ConfigEffectiveStatement`` only gives the local substatement.
- **Codecs and parser utilities.** ``XmlCodecFactory.codecFor()``
  accepts ``TypeDefinitionAware``, and ``ParserStreamUtils`` uses legacy
  schema types. Use the matching compatibility method when the supplied
  statement does not implement the required interface.
- **Grouping references.** Read the parent's ``UsesEffectiveStatement``
  substatements. Their ``argument()`` gives the grouping ``QName``, as
  in the binding generator's ``DataContainerGenerator.linkUsesDependencies()``.
- **Identity relationships.** Compare declared bases using the ``QName``
  arguments of the identity's ``BaseEffectiveStatement`` substatements.
  To resolve full base definitions, look up the identities in
  ``ModuleEffectiveStatement.identities()`` or use
  ``toSchemaNode().getBaseIdentities()``.
- **Effective leaf types.** In 16.1.0, ``LeafEffectiveStatement`` and
  ``LeafListEffectiveStatement`` implement
  ``TypeDefinitionCompat.WithQNameArgument``. Their ``typeDefinition()``
  includes the effective default. In 15.x, use the covariant
  ``leaf.toDataSchemaNode().typeDefinition()`` bridge.

When comparing separately parsed ``EffectiveModelContext`` instances,
node and statement equality does not establish schema equivalence.
Match corresponding nodes by their qualified paths or statement
``argument()`` values and compare the properties that matter. When a
revision is expected to vary, match by local name within the same module
and parent scope.

.. rubric:: 9. Replace bridges with effective-statement lookups

Remove a compatibility bridge only when an effective-statement API can
replace it. Casting to a legacy interface still depends on the
implementation and can break as the two hierarchies evolve independently.

.. code-block:: java

   // before: bridges through DataSchemaCompat first
   private void doPrintMandatory(EffectiveStatement<?, ?> statement) {
       if (toDataSchemaNode(statement) instanceof MandatoryAware mandatory && mandatory.isMandatory()) {
           // ...
       }
   }

   // after: look up the substatement directly (pattern 6) instead of
   // bridging to the old model just to read one boolean
   private void doPrintMandatory(EffectiveStatement<?, ?> statement) {
       if (statement.findFirstEffectiveSubstatementArgument(MandatoryEffectiveStatement.class)
               .orElse(Boolean.FALSE)) {
           // ...
       }
   }

MD-SAL Impacts
--------------

Binding data-tree paths
^^^^^^^^^^^^^^^^^^^^^^^

``DataTreeIdentifier.path()`` now returns ``DataObjectReference``.
The binding ``ActionService.getActionHandle()`` overloads likewise take
a ``DataObjectReference`` in place of ``InstanceIdentifier``.
Update callers to use binding references, as described in the YANG Tools
upgrade above. See `the data-tree identifier change
<https://github.com/opendaylight/mdsal/commit/1700333239>`__ and
`the ActionService change <https://github.com/opendaylight/mdsal/commit/88ef8393c6>`__.

In-memory datastore
^^^^^^^^^^^^^^^^^^^

Replace the ``mdsal-dom-inmemory-datastore`` dependency with
``dom-store-inmemory``. Code that instantiated the implementation
directly should obtain an ``InMemoryDOMStore`` through its
``InMemoryDOMStoreFactory`` service. Standalone callers can create the
factory with ``InMemoryDOMStoreFactoryModule.provideInMemoryDOMStoreFactory()``
by supplying a ``DataTreeFactory``. The new ``odl-mdsal-1node-binding``
and ``odl-mdsal-1node-dom`` features provide services for single-node
deployments. See `MDSAL-909 <https://lf-opendaylight.atlassian.net/browse/MDSAL-909>`__.

IETF Liaison Project Impacts
----------------------------

Align dependencies on shared IETF YANG models with IETF 3.0.1. If your
custom Karaf features pin the IETF model feature range, move it from
``[2,3)`` to ``[3,4)``.

NETCONF Impacts
---------------

RESTCONF features
^^^^^^^^^^^^^^^^^

Use ``odl-restconf-nb`` for RESTCONF and ``odl-restconf-openapi`` for
OpenAPI. The JAX-RS variants ``odl-restconf-nb-jaxrs`` and
``odl-restconf-openapi-jaxrs`` are deprecated as of NETCONF 12.0.2.
See `NETCONF-1687 <https://lf-opendaylight.atlassian.net/browse/NETCONF-1687>`__.

IETF-based NETCONF Call Home
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Netconf added a new ``odl-netconf-callhome-server`` revision
(``2026-06-05``) reusing ``ietf-netconf-client`` groupings, and
``IetfZeroTouchCallHomeServerProvider`` now reads listen endpoints from the
datastore, requiring a ``DataBroker``. Pass the binding ``DataBroker`` to
the provider and register the new ``callhome-server`` model revision:

.. code-block:: java

   // before
   this.provider = new IetfZeroTouchCallHomeServerProvider(timer, dispatcher, authProvider,
           mountStatusReporter, configuration);

   // after
   this.provider = new IetfZeroTouchCallHomeServerProvider(timer, dispatcher, authProvider,
           mountStatusReporter, dataBroker, configuration);

.. code-block:: java

   // before
   org.opendaylight.yang.svc.v1.urn.opendaylight.params.xml.ns.yang.netconf.callhome.server.rev240129
               .YangModuleInfoImpl.INSTANCE

   // after
   org.opendaylight.yang.svc.v1.urn.opendaylight.params.xml.ns.yang.netconf.callhome.server.rev260605
               .YangModuleInfoImpl.INSTANCE

See `commit e1a949c6 <https://github.com/opendaylight/netconf/commit/e1a949c641b002b4a52f4cff7abb92425ebdc1f1>`__
and `commit 92b04ac5 <https://github.com/opendaylight/netconf/commit/92b04ac511096cf7d5858c5f44f09142ac6b0ae7>`__.

AAA Impacts
-----------

Use aaa-encrypt-service-api
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The plain ``aaa-encrypt-service`` artifact no longer exists; depend on
``aaa-encrypt-service-api`` instead:

.. code-block:: xml

   <dependency>
       <groupId>org.opendaylight.aaa</groupId>
       <artifactId>aaa-encrypt-service-api</artifactId>
   </dependency>

See `opendaylight/aaa@69e41a7 <https://github.com/opendaylight/aaa/commit/69e41a7>`__.

gNMI Impacts
------------

gNMI 4.0.0 uses ``odl-restconf-nb`` in its Karaf feature dependencies
in place of ``odl-restconf``. Update custom features that install the
old RESTCONF feature alongside gNMI. See `the gNMI feature change
<https://github.com/opendaylight/gnmi/commit/2e89249>`__.

Controller Impacts
-------------------

Controller removed ``ActorSystemProvider``/``ActorSystemProviderImpl`` in
favor of ``ActorSystemInstance``/``ActorSystemCreator`` living in
``pekko-support``, and ``DefaultDatastoreContextIntrospectorFactory`` now
requires a ``DataTreeFactory`` to be injected.

Replace ActorSystemProvider with ActorSystemCreator
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Create the actor system through ``ActorSystemCreator``, obtained via
``ServiceLoader``, instead of instantiating ``ActorSystemProviderImpl``
directly. Its configuration is now expected under the ``odl-cluster-data``
root, so wrap your Pekko config accordingly. ``QuarantinedMonitorActor``
is replaced by ``ActorSystemCreator.Callbacks``, which reports
quarantine/member-down events, and shutdown goes through
``shutdownAndWait(Duration)`` instead of closing the provider and
separately awaiting actor-system termination:

.. code-block:: java

   // before
   this.actorSystemProvider = new ActorSystemProviderImpl(this.actorSystemClassLoader,
           QuarantinedMonitorActor.props(() -> { }), this.actorSystemConfig);

   // after
   this.actorSystemProvider = ServiceLoader.load(ActorSystemCreator.class).findFirst()
           .orElseThrow(() -> new IllegalStateException("No ActorSystemCreator available"))
           .createInstance("opendaylight-cluster-data", this.actorSystemConfig.atKey("odl-cluster-data"),
                   new ActorSystemCreator.Callbacks() {
                       @Override
                       public void onLocalDown() {
                           LOG.warn("This member has been downed");
                       }

                       @Override
                       public void onRemoteQuarantined(final Address quarantinedBy) {
                           LOG.warn("Actor system quarantined by {}", quarantinedBy);
                       }
                   });

Anywhere that used to depend on ``ActorSystemProvider`` now depends on
``ActorSystemInstance`` instead; ``actorSystemProvider.getActorSystem()``
becomes ``actorSystemInstance.actorSystem()``, and shutdown changes from
``actorSystemProvider.close()`` plus separately awaiting a termination
future to a single ``actorSystemInstance.shutdownAndWait(Duration)`` call.

See `commit 6bc751c3 <https://github.com/opendaylight/controller/commit/6bc751c392ac2056bc1c200a3b3db8a6bc53db27>`__
and `commit 389947fb <https://github.com/opendaylight/controller/commit/389947fb3be9f024c1c988fbdca9ec06abcb1a46>`__.

Provide a DataTreeFactory to the introspector factory
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``DefaultDatastoreContextIntrospectorFactory`` now takes a
``DataTreeFactory`` as its first constructor argument. Supply the
reference implementation from ``ReferenceDataTreeFactoryModule``, which
requires adding the new ``yang-data-tree-ri`` runtime dependency:

.. code-block:: xml

   <dependency>
       <groupId>org.opendaylight.yangtools</groupId>
       <artifactId>yang-data-tree-ri</artifactId>
   </dependency>

.. code-block:: java

   // before
   new DefaultDatastoreContextIntrospectorFactory(new DefaultRaftPolicyResolver(), codec.currentSerializer());

   // after
   new DefaultDatastoreContextIntrospectorFactory(
           ReferenceDataTreeFactoryModule.provideDataTreeFactory(),
           new DefaultRaftPolicyResolver(),
           codec.currentSerializer());

See `commit 0e65bdb6 <https://github.com/opendaylight/controller/commit/0e65bdb618a51e0a0e94cfa8c9c39cdc2e3f4166>`__.

Add the org.osgi.framework runtime dependency
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The new ``ActorSystemCreator`` discovers ``PekkoAccessibleClasses``
providers through ``ServiceLoader``. Without ``org.osgi.framework`` on the
class path, reflective constructor lookup fails with
``NoClassDefFoundError`` and the actor system cannot be created:

.. code-block:: xml

   <dependency>
       <groupId>org.osgi</groupId>
       <artifactId>org.osgi.framework</artifactId>
       <scope>runtime</scope>
   </dependency>

Remove SimpleReplicatedLogEntrySerializer from the Pekko config
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Controller removed ``SimpleReplicatedLogEntrySerializer``, as
``SimpleReplicatedLogEntry`` is no longer stored in Pekko persistence.
Drop the matching ``serializers``/``serialization-bindings`` entries from
your Pekko configuration, otherwise the actor system fails to start with
``ClassNotFoundException``:

.. code-block:: text

   # before
   serializers {
     java = "org.apache.pekko.serialization.JavaSerializer"
     proto = "org.apache.pekko.remote.serialization.ProtobufSerializer"
     simpleReplicatedLogEntry = "org.opendaylight.controller.cluster.raft.persisted.SimpleReplicatedLogEntrySerializer"
   }
   serialization-bindings {
     "com.google.protobuf.Message" = proto
     "org.opendaylight.controller.cluster.raft.persisted.SimpleReplicatedLogEntry" = simpleReplicatedLogEntry
   }

See `commit 6495c4a4 <https://github.com/opendaylight/controller/commit/6495c4a46456fa9f22daf6406e0385d79ab10a1f>`__.

BGP-PCEP Impacts
-----------------

Use DefinedSetsIndex for StatementActivator
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

bgpcep factored ``DefinedSetsIndex`` out of ``StatementActivator``, which
now takes a ``DefinedSetsIndex`` instead of a ``DataBroker``. If you only
have a ``DataBroker`` on hand, wrap it in ``LegacyDefinedSetsIndex``, the
``DataBroker``-backed implementation, rather than reworking every caller:

.. code-block:: java

   // before
   new StatementActivator(dataBroker)

   // after
   new StatementActivator(new LegacyDefinedSetsIndex(dataBroker))

See `commit fc9ae396 <https://github.com/opendaylight/bgpcep/commit/fc9ae396d691e8d9532598069fe151dec5d9f22c>`__.
