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
2026.09 Manganese, requires Java 21, both during compile-time and run-time.
Make sure to install JDK 21 corresponding to at least ``openjdk-21.0.8``,
and that the ``JAVA_HOME`` environment variable points to the JDK directory.

Version Bump
^^^^^^^^^^^^
Before performing platform upgrade, do the following to bump the odlparent
versions (for example, `bump-odl-version <https://github.com/skitt/odl-tools/blob/master/bump-odl-version>`_):

1. Update the odlparent version from 14.3.7 to 15.0.2. There should
   not be any reference to **org.opendaylight.odlparent**, except
   for 15.0.2. This includes custom ``feature.xml`` templates
   (``src/main/feature/feature.xml``), the version range should
   be "[15,16)".

 .. code-block:: shell

  bump-odl-version odlparent 14.3.7 15.0.2

2. Update the direct yangtools version references from 15.1.5 to 16.1.0,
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
Before performing platform upgrade, users must also install
any dependent project. To locally install a dependent project,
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

   <feature name="odl-infrautils-caches">
       <feature version="[15,16)">odl-guava</feature>
   </feature>

ODL Parent Impacts
------------------
None. Just make sure to sync up with odlparent dependencies `as seen here.
<https://github.com/opendaylight/odlparent/compare/v14.3.7...v15.0.2>`_

YANG Tools Impacts
------------------

Remove DefaultDynamicBindingDataCodec
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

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

Migrating from SchemaNode-family APIs to DeclaredStatement/EffectiveStatement
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

``org.opendaylight.yangtools.yang.model.api.SchemaNode`` and its family
(``RpcDefinition``, ``NotificationDefinition``, ``DataSchemaNode``, and so
on) are the "old model" API yangtools exposes for inspecting a parsed YANG
schema. They are considered morally deprecated in favor of
``DeclaredStatement``/``EffectiveStatement``, and parts of the old API are
actively being removed - for example `YANGTOOLS-1771
<https://lf-opendaylight.atlassian.net/browse/YANGTOOLS-1771>`__ removed
``UnknownSchemaNode`` entirely. The old and new APIs are not going away at
the same time across all of yangtools - some accessors (e.g.
``Module.getRpcs()``, ``Module.getNotifications()``,
``ModuleLike.getAugmentations()``) still return old-model types, because
that part of the public API has not moved yet. Migration is therefore
incremental: replace what you can with ``EffectiveStatement``, and bridge
to/from the old model at the remaining edges. The patterns below apply to
any project depending on yangtools, not just this one.

Prefer ``DeclaredStatement``/``EffectiveStatement`` over ``SchemaNode``
whenever you are writing new code against an ``EffectiveModelContext``,
already holding an ``EffectiveStatement`` from somewhere (don't convert it
to a ``SchemaNode`` just to keep old call sites working), walking the
schema tree, or looking up a substatement that every statement kind
carries the same way (pattern 6 below). Keep reaching for
``SchemaNode``-family types when an accessor's return type has not moved
yet, a downstream API you don't own still requires a ``SchemaNode``-typed
argument, or the thing you need genuinely has no ``EffectiveStatement``-side
equivalent (pattern 8).

Key vocabulary:

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Type
     - Purpose
   * - ``EffectiveStatement<A, D>``
     - Base type for every effective statement. ``argument()`` returns the
       statement's argument (a ``QName`` for schema-tree statements),
       replacing ``SchemaNode.getQName()``. Also exposes generic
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
       This is the direct ``EffectiveStatement`` replacement for
       ``SchemaNode``.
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
   QName qname = schemaNode.getQName();

   // after
   QName qname = effectiveStatement.argument();

.. rubric:: 2. Bridge a collection of old-model types to their EffectiveStatement view

Where an accessor still returns a ``Collection`` of old-model objects
(because it hasn't moved yet), don't add a ``SchemaNode`` bound to your own
helper method - accept ``EffectiveStatementEquivalent`` instead and bridge
element by element:

.. code-block:: java

   // before: bound to the deprecated SchemaNode
   private static <T extends SchemaNode> Optional<T> findDefinition(
           QName qname, Collection<T> nodes) {
       return nodes.stream()
           .filter(node -> node.getQName().getLocalName().equals(qname.getLocalName()))
           .collect(...);
   }

   // after: bound to the schema-tree EffectiveStatement, bridged via
   // EffectiveStatementEquivalent - works for any schema-tree definition,
   // not just the ones that happen to still be SchemaNode
   private static <E extends SchemaTreeEffectiveStatement<?>> Optional<E> findDefinition(
           QName qname, Collection<? extends EffectiveStatementEquivalent<E>> nodes) {
       return nodes.stream()
           .map(EffectiveStatementEquivalent::asEffectiveStatement)
           .filter(stmt -> stmt.argument().getLocalName().equals(qname.getLocalName()))
           .collect(...);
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

If actions need to be kept separate from "plain" data/choice/case children
(e.g. because they are rendered differently), it is tempting to write one
combined loop that routes each child to the right bucket with a single
``switch``. In practice this is rarely worth it: the two kinds of children
are almost never needed together at the same call site, so a shared loop
just means every caller does the filtering work it didn't ask for. Two
small, clearly-named helpers (``dataChildren()``/``actionChildren()``,
each a guard plus a single ``instanceof`` filter over ``schemaTreeNodes()``)
are easier to read and just as cheap to call independently.

.. rubric:: 6. Generalize substatement lookups instead of hand-rolling a search

A ``status``/``description``/``reference``/``when``/``must`` lookup does
not need a per-project helper that manually loops
``effectiveSubstatements()`` looking for the right subtype -
``EffectiveStatement`` already exposes a generic, uniform search for
exactly this:

.. code-block:: java

   // before: a hand-rolled loop, one copy per project (or worse, per call site)
   private static Status status(EffectiveStatement<?, ?> statement) {
       for (EffectiveStatement<?, ?> sub : statement.effectiveSubstatements()) {
           if (sub instanceof StatusEffectiveStatement status) {
               return status.argument();
           }
       }
       return Status.CURRENT;
   }

   // after: the same search, expressed once, generically, by yangtools itself
   private static Status status(EffectiveStatement<?, ?> statement) {
       return statement.findFirstEffectiveSubstatement(StatusEffectiveStatement.class)
               .map(StatusEffectiveStatement::argument)
               .orElse(Status.CURRENT);
   }

``findFirstEffectiveSubstatementArgument(Class)`` saves the extra
``.map(...::argument)`` step when you only need the argument, and
``filterEffectiveStatements(Class)`` returns every match instead of just
the first (useful for e.g. ``must``, where a node can have several). All
three work on *any* ``EffectiveStatement``, regardless of its concrete
kind - there is no need to check whether the statement implements a
type-specific "optional in" marker interface first, the way you would for
a type-specific convenience method.

.. rubric:: 7. Don't re-guard what a type is documented to always provide

A runtime ``instanceof EffectiveStatementEquivalent`` guard is the right
default when the compile-time type doesn't already guarantee the bridge
statically (as in pattern 2, above). But for almost every concrete
old-model definition interface, the guard is pure dead code: ``Module``,
``Submodule``, ``RpcDefinition``, ``NotificationDefinition``,
``ActionDefinition``, ``GroupingDefinition``, every schema-tree node
interface (``ContainerSchemaNode``, ``ListSchemaNode``,
``ChoiceSchemaNode``, ``CaseSchemaNode``, ``LeafSchemaNode``,
``LeafListSchemaNode``, ``AnydataSchemaNode``, ``AnyxmlSchemaNode``, and
so on), ``IdentitySchemaNode``, and several more each implement one of
several marker mixins (``DocumentedNode.Mixin``, ``DataNodeContainer.Mixin``,
``ActionNodeContainer.Mixin``, ``NotificationNodeContainer.Mixin``, and
others - see the vocabulary table above) that statically guarantee
``asEffectiveStatement()`` - there is no legitimate code path where the
check fails for any of them.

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

The generic, non-statement-tied supertypes (``DataSchemaNode``,
``TypedDataSchemaNode``) are the exception: they don't correspond to a
single ``EffectiveStatement`` subtype, so they carry no such mixin, and a
guard around them stays necessary. The point is not "guards are bad",
it's "don't keep a guard once you've confirmed it can never actually
trigger".

.. rubric:: 8. Know where to stop: recurring "no equivalent exists" boundaries

Not everything has moved to ``EffectiveStatement`` yet, and trying to force
a migration where there genuinely is no equivalent just wastes time. One
boundary comes up repeatedly enough across projects that it's worth
recognizing on sight:

-  **Identity relationships.** ``IdentitySchemaNode.getBaseIdentities()``
   (used to compare an identity's own declared base identities between two
   model revisions) has no ``IdentityEffectiveStatement``-side equivalent.
   Bridge via ``identityEffectiveStatement.toSchemaNode()`` at exactly that
   one call, and leave the rest of the surrounding code on
   ``EffectiveStatement``.

Before assuming a third-party API (a codec, a parser library) forces the
same kind of bridge, check what it actually requires first: several
old-model parameter types (e.g. ``TypeDefinitionAware``) are also
implemented by their ``EffectiveStatement`` counterpart (here,
``TypeEffectiveStatement``, via ``TypeDefinitionCompat``), so the bridge
may not be needed at all. The same caution applies to boundaries carried
forward from an older version of this guide: a leaf/leaf-list's
*effective* type (including its own ``default``) used to need the
old-model ``TypedDataSchemaNode.typeDefinition()`` cast, because no
``EffectiveStatement``-side accessor layered the default the same way.
That stopped being true in yangtools 16.1.0 (the version this guide
upgrades to): ``LeafEffectiveStatement``/``LeafListEffectiveStatement``
now implement ``TypeDefinitionCompat.WithQNameArgument`` directly, so
``leafStatement.typeDefinition()`` already applies the same layering and
the old-model cast is no longer needed. Recheck a "no equivalent exists"
boundary against the actual yangtools version you depend on before
copying it forward - it is a moving target, not a permanent fact. Leave a
short comment at any bridge you do keep, explaining *why* - "no
equivalent exists" is not obvious from the code alone, and the next
person to touch that line needs to be able to tell "this is a deliberate,
permanent boundary" apart from "this is leftover work nobody got to yet"
without re-deriving the same research.

.. rubric:: 9. Sweep for redundant bridges once the initial pass is "done"

A first migration pass tends to bridge defensively wherever it's not
immediately obvious that a direct cast is safe - and that's the right call
*at the time*, when you don't yet have a codebase-wide picture of which
casts are actually guaranteed. Once the bulk of the migration has landed,
grep the project for ``instanceof DataSchemaCompat`` / ``.toDataSchemaNode()``
/ ``instanceof EffectiveStatementEquivalent`` and check each hit again with
the fuller picture in hand - some of them will turn out to already be
redundant now that the surrounding code only ever reaches that line with a
statement kind that's guaranteed to support the direct cast. Be careful
what "redundant" actually means here, though: an ``instanceof`` check
against an *old-model* interface (e.g. ``MandatoryAware``) only ever
succeeds at runtime because the concrete implementation class happens to
also implement the old-model hierarchy - that is hidden old-model coupling,
not a redundant bridge, and dropping the earlier bridge without also
dropping the old-model-typed check just moves the coupling instead of
removing it:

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

This sweep is cheap (it's a grep, not a redesign) and it's the kind of
follow-up that is easy to skip once a migration "works" - make it a
deliberate, separate step rather than assuming the first pass already
found every redundant bridge.

MD-SAL Impacts
--------------
None.

IETF Liaison Project Impacts
----------------------------
None.

Netconf Impacts
---------------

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

GNMI Impacts
------------
None.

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
