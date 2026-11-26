.. _migrating-from-schemanode:

Migrating from SchemaNode to EffectiveStatement
================================================

.. note::

   This is a living document. It describes a general migration pattern -
   replacing yangtools' "old model" ``SchemaNode``-family API with
   ``DeclaredStatement``/``EffectiveStatement`` - applicable to *any*
   ODL-based project, not just a specific one. It is illustrated with real,
   worked examples from three projects that have gone through it:
   ``lighty-core``, ``lighty-netconf-simulator``, and ``lighty-yang-validator``
   (LYV). If your project depends on yangtools and still uses ``SchemaNode``,
   ``RpcDefinition``, ``DataSchemaNode``, and so on, the patterns below apply
   to you regardless of which project you maintain.

Why migrate
------------

``org.opendaylight.yangtools.yang.model.api.SchemaNode`` and its family
(``RpcDefinition``, ``NotificationDefinition``, ``DataSchemaNode``, and so
on) are the "old model" API that yangtools exposed for inspecting a parsed
YANG schema. They are considered morally deprecated: yangtools has been
moving toward ``DeclaredStatement``/``EffectiveStatement`` for a long time,
because that API was designed with the benefit of hindsight after
implementing everything on top of ``SchemaNode`` first. Parts of the old
API are actively being removed - for example `YANGTOOLS-1771
<https://lf-opendaylight.atlassian.net/browse/YANGTOOLS-1771>`__ removed
``UnknownSchemaNode`` entirely.

The old and new APIs are not going away at the same time across all of
yangtools - some accessors (e.g. ``Module.getRpcs()``,
``Module.getNotifications()``, ``ModuleLike.getAugmentations()``) still
return old-model types, because that part of the public API has not moved
yet. Migration is therefore incremental: replace what you can with
``EffectiveStatement``, and bridge to/from the old model at the remaining
edges.

When EffectiveStatement is preferred
-------------------------------------

Prefer ``DeclaredStatement``/``EffectiveStatement`` over ``SchemaNode``
whenever you are:

-  Writing new code that inspects an ``EffectiveModelContext`` (looking up
   rpcs, notifications, actions, data nodes, etc).
-  Touching code that already receives an ``EffectiveStatement`` from
   somewhere (e.g. ``SchemaInferenceStack``, ``DataSchemaContext``) - don't
   convert it to a ``SchemaNode`` just to keep old call sites working.
-  Doing a tree-walk over the schema (recursing into containers, choices,
   cases, actions, etc). ``SchemaTreeAwareEffectiveStatement.schemaTreeNodes()``
   and the sealed ``SchemaTreeEffectiveStatement`` hierarchy give you a single,
   consistent way to walk the tree, instead of a chain of
   ``instanceof DataSchemaNode`` / ``instanceof ActionNodeContainer`` checks.
-  Writing a generic helper method that only needs a node's ``QName`` and its
   position in the schema tree - ``EffectiveStatement.argument()`` is cheaper
   and does not carry the accumulated baggage of the ``SchemaNode`` interface
   hierarchy (``getPath()``, ``isAddedByUses()``, etc., much of which is
   already gone or deprecated).
-  Looking up a substatement that every statement kind can carry the same
   way (``status``, ``description``, ``reference``, ``when``, ``must``) -
   these have a single, generic lookup on ``EffectiveStatement`` itself (see
   pattern 6 below), so there is no good reason to keep a hand-rolled,
   per-project version of the same search.

You still have to reach for ``SchemaNode``-family types when:

-  Calling an accessor whose return type has not moved yet
   (``Module.getRpcs()``, ``Module.getNotifications()``,
   ``ModuleLike.getAugmentations()``) - bridge from the result, see below.
-  A downstream API you don't own still requires a ``SchemaNode``-typed
   argument (e.g. ``DataSchemaContext.dataSchemaNode()`` in yangtools'
   ``yang-data-util``, used for XML/JSON codec resolution).
-  The thing you need genuinely has no ``EffectiveStatement``-side
   equivalent yet - see pattern 9, "know where to stop", before spending
   time trying to force one.

Key vocabulary
--------------

.. list-table::
   :widths: 25 75
   :header-rows: 1

   * - Type
     - Purpose
   * - ``EffectiveModelContext``
     - Root of the parsed, cross-referenced schema. Unchanged by this
       migration - it is the starting point either way.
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
       This is the direct EffectiveStatement replacement for
       ``SchemaNode``.
   * - ``EffectiveStatementEquivalent<E>``
     - Implemented by old-model types that still wrap an effective
       statement internally (e.g. ``RpcDefinition``,
       ``NotificationDefinition``, ``Module``). ``asEffectiveStatement()``
       gives you the ``E`` (e.g. ``RpcEffectiveStatement``) without
       re-parsing anything - it is a simple, cheap bridge. Some old-model
       types are *guaranteed* to implement this via a marker mixin - see
       ``DocumentedNode.Mixin`` below and pattern 7.
   * - ``DocumentedNode.Mixin<E>``
     - Implemented by ``Module`` and ``Submodule`` specifically (via their
       own ``ModuleEffectiveStatement``/``SubmoduleEffectiveStatement``
       mixins), and it extends ``EffectiveStatementEquivalent<E>``. In
       practice this means ``module.asEffectiveStatement()`` is *always*
       available on any real ``Module``/``Submodule`` instance - there is
       no legitimate runtime case where the ``instanceof
       EffectiveStatementEquivalent`` guard around it can fail. See
       pattern 7.
   * - ``DataCompat<A, D>`` / ``DataSchemaCompat<A, D>``
     - The bridge in the *other* direction, added specifically to aid this
       migration (``@since 15.0.0``). ``DataSchemaCompat`` is implemented
       by effective statements that can still be viewed as a legacy
       ``DataSchemaNode`` via ``toDataSchemaNode()``; ``DataCompat`` extends
       it and adds ``toDataNodeContainer()`` for statements that are also
       old-model containers. Useful as an escape hatch when a caller you
       don't control (yet) still needs the old type - but check pattern 10
       before assuming you need it at every call site that compiles with
       it.

Migration patterns
-------------------

1. Replace ``getQName()`` with ``argument()``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: java

   // before
   QName qname = schemaNode.getQName();

   // after
   QName qname = effectiveStatement.argument();

2. Bridge a collection of old-model types to their EffectiveStatement view
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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

3. Get to an rpc's input/output
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: java

   // before
   QName inputQName = rpcDefinition.getInput().getQName();
   QName outputQName = rpcDefinition.getOutput().getQName();

   // after
   QName inputQName = rpcEffectiveStatement.inputStatement().argument();
   QName outputQName = rpcEffectiveStatement.outputStatement().argument();

4. Escape hatch for callers you don't control yet
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you need to hand a result to code that still expects the old model
(and migrating that code is out of scope right now), use ``DataCompat``
instead of reimplementing a bridge:

.. code-block:: java

   NotificationDefinition legacyView = notificationEffectiveStatement.toDataNodeContainer();

5. Walk the schema tree uniformly
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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

The walk needs a root to start from. ``EffectiveModelContext`` itself does
not expose ``schemaTreeNodes()`` (it only offers ``findSchemaTreeNode()``
by known path), so start from each ``Module`` instead, bridged to its
``ModuleEffectiveStatement`` the same way as pattern 2:

.. code-block:: java

   for (Module module : effectiveModelContext.getModules()) {
       findAction(module.asEffectiveStatement(), builder, path);
   }

If actions need to be kept separate from "plain" data/choice/case children
(e.g. because they are rendered differently), it is tempting to write one
combined loop that routes each child to the right bucket with a single
``switch``. In practice this is rarely worth it: the two kinds of children
are almost never needed together at the same call site, so a shared loop
just means every caller does the filtering work it didn't ask for. Two
small, clearly-named helpers (``dataChildren()``/``actionChildren()``,
each a guard plus a single ``instanceof`` filter over ``schemaTreeNodes()``)
are easier to read and just as cheap to call independently. This exact
split showed up independently in four different files across LYV - see
the LYV worked example below.

6. Generalize substatement lookups instead of hand-rolling a search
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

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

7. Don't re-guard what a type is documented to always provide
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pattern 2's ``instanceof EffectiveStatementEquivalent`` guard is the right
default for a *generic* parameter whose concrete runtime type you don't
control. But for a few specific, well-known old-model types, the guard is
pure dead code: ``Module`` and ``Submodule`` are documented to always
implement ``EffectiveStatementEquivalent`` (via ``DocumentedNode.Mixin``,
see the vocabulary table above), so every real instance passes the check -
there is no legitimate code path where it fails.

.. code-block:: java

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

Don't generalize this to every type, though - verify the specific
guarantee (read the interface's own Javadoc, or check with ``javap``
against the actual yangtools version you depend on) before dropping a
guard. The point is not "guards are bad", it's "don't keep a guard once
you've confirmed it can never actually trigger".

8. Operate on "current position", not on threaded old/new node pairs
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Code that walks two schema trees in lock-step (e.g. a backward-compatibility
checker comparing an old and a new revision of the same module) often used
to thread a pair of ``DataSchemaNode`` parameters through every single
check method, purely so each check had something to call ``.getQName()``/
``.getWhenCondition()`` on. If you already have a position-tracking helper
in hand (``SchemaInferenceStack`` or similar) that is positioned at the
node being checked, let each check method read its own inputs from that
position instead of receiving them as parameters:

.. code-block:: java

   // before: every check method takes the pair it needs
   private void checkWhen(DataSchemaNode oldNode, DataSchemaNode newNode) {
       Optional<? extends QualifiedBound> newWhen = newNode.getWhenCondition();
       Optional<? extends QualifiedBound> oldWhen = oldNode.getWhenCondition();
       // ...
   }

   // after: each check reads its own inputs off the stacks' current position
   private void checkWhen() {
       Optional<? extends QualifiedBound> newWhen = newSchemaIS.currentStatement()
               .findFirstEffectiveSubstatementArgument(WhenEffectiveStatement.class);
       Optional<? extends QualifiedBound> oldWhen = oldSchemaIS.currentStatement()
               .findFirstEffectiveSubstatementArgument(WhenEffectiveStatement.class);
       // ...
   }

This is not strictly an "old model vs. EffectiveStatement" change - you
could do it with ``DataSchemaNode`` too - but the two migrations compose
naturally: once you're generalizing the lookups anyway (pattern 6), it is
the right moment to also stop passing the same two nodes into every method
in the class.

9. Know where to stop: recurring "no equivalent exists" boundaries
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Not everything has moved to ``EffectiveStatement`` yet, and trying to force
a migration where there genuinely is no equivalent just wastes time. Three
boundaries come up repeatedly enough across projects that it's worth
recognizing them on sight, rather than rediscovering each one from scratch:

-  **Default-value layering.** ``TypeEffectiveStatement.typeDefinition()``
   gives you the bare ``type`` statement's own ``TypeDefinition`` - it does
   *not* reflect a leaf's own ``default``. ``TypedDataSchemaNode.typeDefinition()``
   layers that default on top. There is no ``EffectiveStatement``-side
   accessor that does the same layering, so a leaf/leaf-list's effective
   type still has to go through the old-model ``TypedDataSchemaNode`` cast.
-  **Identity relationships.** ``IdentitySchemaNode.getIdentities()`` /
   ``getBaseIdentities()`` (used to compare an identity's own declared base
   identities between two model revisions) have no
   ``IdentityEffectiveStatement``-side equivalent. Bridge via
   ``identityEffectiveStatement.toSchemaNode()`` at exactly that one call,
   and leave the rest of the surrounding code on ``EffectiveStatement``.
-  **Third-party codec/parser library boundaries.** Libraries that predate
   this migration (yangtools' own XML/JSON normalized-node codecs among
   them) often still take old-model types as their public parameter type -
   e.g. ``XmlCodecFactory.codecFor(TypeDefinitionAware, ...)`` or
   ``AbstractNodeDataWithSchema.of(DataSchemaNode)``. You don't control
   their signature, so bridge at that one call and move on:

.. code-block:: java

   // left as is because XmlCodecFactory.codecFor() is old-model-only
   // (TypeDefinitionAware), no EffectiveStatement equivalent
   checkArgument(node instanceof TypedDataSchemaNode);
   TypeAwareCodec<?, NamespaceContext, ?> xmlCodec =
           codecs.codecFor((TypedDataSchemaNode) node, schemaIS);

In all three cases, leave a short comment at the bridge explaining *why* -
"no equivalent exists" is not obvious from the code alone, and the next
person to touch that line (including a future you, or an LLM coding agent
re-auditing the file) needs to be able to tell "this is a deliberate,
permanent boundary" apart from "this is leftover work nobody got to yet"
without re-deriving the same research.

10. Sweep for redundant bridges once the initial pass is "done"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A first migration pass tends to bridge defensively wherever it's not
immediately obvious that a direct cast is safe - and that's the right call
*at the time*, when you don't yet have a codebase-wide picture of which
casts are actually guaranteed. Once the bulk of the migration has landed,
grep the project for ``instanceof DataSchemaCompat`` / ``.toDataSchemaNode()``
/ ``instanceof EffectiveStatementEquivalent`` and check each hit again with
the fuller picture in hand - some of them will turn out to already be
redundant now that the surrounding code only ever reaches that line with a
statement kind that's guaranteed to support the direct cast:

.. code-block:: java

   // before: bridges through DataSchemaCompat first
   private void doPrintMandatory(EffectiveStatement<?, ?> statement) {
       if (toDataSchemaNode(statement) instanceof MandatoryAware mandatory && mandatory.isMandatory()) {
           // ...
       }
   }

   // after: MandatoryAware is implemented directly by every statement kind
   // doPrintSchema() ever dispatches here, confirmed by re-checking the
   // dispatch after the fact - no bridge needed
   private void doPrintMandatory(EffectiveStatement<?, ?> statement) {
       if (statement instanceof MandatoryAware mandatory && mandatory.isMandatory()) {
           // ...
       }
   }

This sweep is cheap (it's a grep, not a redesign) and it's the kind of
follow-up that is easy to skip once a migration "works" - make it a
deliberate, separate step rather than assuming the first pass already
found every redundant bridge.

Worked example: ``lighty-core`` (``ConverterUtils``)
------------------------------------------------------

``io.lighty.codecs.util.ConverterUtils`` used to look up rpcs and
notifications by ``QName`` and return old-model types:

.. code-block:: java

   public static Optional<? extends RpcDefinition> loadRpc(
           EffectiveModelContext effectiveModelContext, QName rpcQName) {
       Optional<Module> findModule = findModule(effectiveModelContext, rpcQName);
       if (findModule.isEmpty()) {
           return Optional.empty();
       }
       return findDefinition(rpcQName, findModule.get().getRpcs());
   }

   private static <T extends SchemaNode> Optional<T> findDefinition(QName qname, Collection<T> nodes) {
       List<T> foundNodes = nodes.stream()
           .filter(node -> node.getQName().getLocalName().equals(qname.getLocalName()))
           .collect(Collectors.toList());
       return Optional.ofNullable(foundNodes.size() != 1 ? null : foundNodes.get(0));
   }

The first migration pass moved these two methods to
``RpcEffectiveStatement``/``NotificationEffectiveStatement`` return types,
following pattern 2 above. That migration turned out to be short-lived,
though - for a different reason than anything above: a separate, unrelated
piece of cleanup (``LIGHTY-457``) found that ``loadRpc()``/``loadNotification()``
had exactly one consumer in the whole ``lighty`` codebase
(``lighty-netconf-simulator``), and nothing in ``lighty-core`` itself used
them. Keeping them in ``lighty-core`` only meant that module had to carry
and maintain code it did not use, so they were deleted from
``ConverterUtils`` entirely and recreated, from scratch, inside
``lighty-netconf-simulator`` - see the worked example below.

The lesson generalizes beyond this one case: **before migrating a method,
check whether it even belongs where it currently lives.** A method with
exactly one consumer outside its own module is a method that is one
``git mv`` away from no longer being your problem - migrating its
signature in place is wasted work if the right fix is to move it to its
actual consumer instead. Grepping for a method's call sites across the
whole dependency graph (not just its own module) is a five-minute check
that can save an entire migration pass.

Worked example: ``lighty-netconf-simulator``
-----------------------------------------------

``lighty-netconf-simulator`` depends on ``lighty-core`` and used to call
``ConverterUtils.loadRpc()``/``loadNotification()`` directly. Once those
methods moved out of ``lighty-core`` (see above), they were recreated
locally as ``ModelUtils.loadRpc()``/``loadNotification()`` in
``lighty-netconf-device``, and then migrated to ``EffectiveStatement`` in
place, following pattern 2:

.. code-block:: java

   // ModelUtils, after
   public static Optional<RpcEffectiveStatement> loadRpc(
           EffectiveModelContext effectiveModelContext, QName rpcQName) {
       return findModule(effectiveModelContext, rpcQName)
           .flatMap(module -> findDefinition(rpcQName, module.getRpcs()));
   }

   private static <E extends SchemaTreeEffectiveStatement<?>> Optional<E> findDefinition(
           QName qname, Collection<? extends EffectiveStatementEquivalent<E>> nodes) {
       List<E> foundNodes = nodes.stream()
           .map(EffectiveStatementEquivalent::asEffectiveStatement)
           .filter(stmt -> stmt.argument().getLocalName().equals(qname.getLocalName()))
           .collect(Collectors.toList());
       return Optional.ofNullable(foundNodes.size() != 1 ? null : foundNodes.get(0));
   }

**Converging two independent migrations of the same code.** Because the
"move the method" cleanup and "migrate to EffectiveStatement" work were
done on separate branches that both touched the same code, they landed on
two *different* names for the new home of these methods - one branch
created a brand-new ``SchemaUtils`` class, the other folded the methods
into the existing ``ModelUtils``. Rebasing the EffectiveStatement migration
onto the branch that won meant it could not just be replayed as-is: every
hunk conflicted against code that no longer existed under that name. The
fix was to re-derive the *intent* of the migration (the return-type and
``findDefinition()`` changes) and re-apply it by hand to the surviving
``ModelUtils`` implementation, rather than trying to force the original
diff to apply. When two branches solve the same underlying problem
differently, don't assume a rebase will resolve cleanly just because both
sides "did the right thing" - check whether they agreed on *where*, not
just *how*.

``RpcOutputRequestProcessor``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: java

   // before
   private RpcDefinition rpcDefinition;

   public void init(NetconfDeviceServices netconfDeviceServices) {
       ...
       Optional<? extends RpcDefinition> rpcDefinitionOptional =
           ModelUtils.loadRpc(schemaContext, getIdentifier());
       this.rpcDefinition = rpcDefinitionOptional.orElseThrow(...);
   }

   protected Absolute getRpcDefInputAbsolutePath() {
       return Absolute.of(rpcDefinition.getQName(), rpcDefinition.getInput().getQName());
   }

.. code-block:: java

   // after
   private RpcEffectiveStatement rpcStatement;

   public void init(NetconfDeviceServices netconfDeviceServices) {
       ...
       Optional<RpcEffectiveStatement> rpcStatementOptional =
           ModelUtils.loadRpc(schemaContext, getIdentifier());
       this.rpcStatement = rpcStatementOptional.orElseThrow(...);
   }

   protected Absolute getRpcDefInputAbsolutePath() {
       return Absolute.of(rpcStatement.argument(), rpcStatement.inputStatement().argument());
   }

Every subclass that used to call ``getRpcDefinition().getQName()`` /
``getRpcDefinition().getInput().getQName()`` (``ToasterServiceAbstractProcessor``,
``NetworkTopologyServiceAbstractProcessor``, ``TriggerNotificationProcessor``)
was updated the same way, to ``getRpcStatement().argument()`` /
``getRpcStatement().inputStatement().argument()`` - following pattern 3
above.

``NotificationOperation``
~~~~~~~~~~~~~~~~~~~~~~~~~~

.. code-block:: java

   // before
   Optional<? extends NotificationDefinition> notificationDefinition =
       ModelUtils.loadNotification(effectiveModelContext, quName);
   ...
   writer = xmlNodeConverter.serializeRpc(
       Absolute.of(notificationDefinition.get().getQName()), containerNode);

.. code-block:: java

   // after
   Optional<NotificationEffectiveStatement> notificationStatement =
       ModelUtils.loadNotification(effectiveModelContext, quName);
   ...
   writer = xmlNodeConverter.serializeRpc(
       Absolute.of(notificationStatement.get().argument()), containerNode);

The subscription bookkeeping elsewhere in the same class
(``effectiveModelContext.getNotifications()``, used to map incoming
subscriptions to stream names) was left untouched: it calls
``EffectiveModelContext.getNotifications()`` directly rather than going
through ``ModelUtils``, and that accessor still returns
``NotificationDefinition`` - it wasn't affected by this change, and there
was nothing to migrate there yet.

``ActionServiceDeviceProcessor`` (tree-walk)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Unlike the return-type swaps above, ``ActionServiceDeviceProcessor``'s
``getAction()``/``findAction()`` did a real tree-walk to discover every
action defined anywhere in the schema, using the old-model interfaces
``DataSchemaNode``, ``ActionNodeContainer``, ``DataNodeContainer``,
``ChoiceSchemaNode`` and ``CaseSchemaNode``. It was migrated using pattern
5 above - see that pattern for the full before/after of the walk itself.

The blast radius wasn't limited to the walk: the map it builds
(``ImmutableMap<Absolute, ActionDefinition>``) threads the old-model
``ActionDefinition`` type through the whole action-dispatch path - the
``execute()``/``findActionInElement()`` lookup, ``getActionInput()``/
``getActionOutput()`` (input/output QName resolution, same pattern 3 as an
rpc's input/output), and the ``StartActionProcessor``/
``ResetActionProcessor`` subclasses each of which carried an
``ActionDefinition`` field of their own. All of it moved to
``ActionEffectiveStatement`` together, since none of these call sites can
be migrated independently of the others - they all pass the same object
through. ``getActionDefinition()`` was renamed to ``getActionStatement()``
to match its new return type, same rationale as
``RpcOutputRequestProcessor``'s ``getRpcDefinition()`` ->
``getRpcStatement()`` rename above.

Worked example: ``lighty-yang-validator`` (LYV)
--------------------------------------------------

LYV is a much larger consumer of the old model than either project above -
its whole job is rendering a parsed YANG schema in several output formats
(``tree``, ``jstree``, ``json-tree``, HTML/console line output) plus
comparing two revisions of the same model (``checkupdatefrom``), so nearly
every one of its format-rendering classes walks the schema tree and reads
statement-level metadata (status, description, config, mandatory, type).
The migration touched roughly fifteen files; rather than listing every one,
this section shows where each pattern above actually came from.

Patterns 6 and 8 together: ``CheckUpdateFrom``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``CheckUpdateFrom`` walks an old and a new module in lock-step via two
``SchemaInferenceStack`` instances, and used to pass a ``(oldNode,
newNode)`` pair of ``DataSchemaNode`` into every one of its dozen or so
``checkXxx()`` methods. Once the walk itself was migrated to
``EffectiveStatement`` (via ``DataSchemaCompat``, pattern 2), each check
method was simplified to read its own inputs directly off
``oldSchemaIS.currentStatement()``/``newSchemaIS.currentStatement()``
instead (pattern 8), and substatement lookups like ``when``/``must``
switched to the generic search (pattern 6) - see ``checkWhen()`` in
pattern 8's own code sample above for the exact before/after.

Pattern 7: dropping defensive guards for ``Module``/``Submodule``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

``CheckUpdateFrom.revisionStatements()`` and a similar helper in
``Analyzer`` both guarded ``module instanceof EffectiveStatementEquivalent``
before calling ``asEffectiveStatement()``. Since ``Module`` always
implements it (``DocumentedNode.Mixin``), both guards were dead code - see
pattern 7's code sample above for the exact before/after.

Pattern 5, recurring independently: ``JsonTree``/``JsTree``/``Tree``/``SchemaSelector``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Each of LYV's four tree-rendering formatters needed the same two things
from a schema-tree node: its "plain" data/choice/case children, and its
action children, kept separate because actions are rendered differently
from everything else. All four ended up with the identical pair of small,
private helpers:

.. code-block:: java

   // repeated, with only the return type changing, in JsonTree, JsTree,
   // Tree and SchemaSelector
   private static List<SchemaTreeEffectiveStatement<?>> dataChildren(EffectiveStatement<?, ?> statement) {
       if (!(statement instanceof SchemaTreeAwareEffectiveStatement<?, ?> aware)) {
           return List.of();
       }
       List<SchemaTreeEffectiveStatement<?>> children = new ArrayList<>();
       for (SchemaTreeEffectiveStatement<?> child : aware.schemaTreeNodes()) {
           if (child instanceof DataTreeEffectiveStatement<?> || child instanceof ChoiceEffectiveStatement
                   || child instanceof CaseEffectiveStatement) {
               children.add(child);
           }
       }
       return children;
   }

   private static List<ActionDefinition> actionChildren(EffectiveStatement<?, ?> statement) {
       if (!(statement instanceof SchemaTreeAwareEffectiveStatement<?, ?> aware)) {
           return List.of();
       }
       List<ActionDefinition> actions = new ArrayList<>();
       for (SchemaTreeEffectiveStatement<?> child : aware.schemaTreeNodes()) {
           if (child instanceof ActionEffectiveStatement && child instanceof ActionDefinition action) {
               actions.add(action);
           }
       }
       return actions;
   }

This was a deliberate decision *not* to deduplicate across files: in each
file, every call site needs exactly one of the two lists, never both for
the same statement, so a shared, generics-based helper would have needed
either an unchecked cast or a ``Predicate`` parameter to express the
``DataTreeEffectiveStatement<?> || ChoiceEffectiveStatement ||
CaseEffectiveStatement`` condition - trading type safety for four fewer
copies of twelve lines each. See pattern 5's own closing note for the
general version of this trade-off.

All three of pattern 9's boundaries, found in LYV
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Pattern 9's recurring "no equivalent" boundaries were found here, not
invented for the guide:

-  Default-value layering: ``Line.resolvePathAndType()`` and
   ``JsonTree.resolveChildMetadata()`` both need a leaf/leaf-list's
   *effective* type (including its own ``default``), which only
   ``TypedDataSchemaNode.typeDefinition()`` provides.
-  Identity relationships: ``CheckUpdateFrom.checkBaseIdentities()``
   bridges via ``identityEffectiveStatement.toSchemaNode()`` specifically
   for ``getBaseIdentities()``, with nothing else in the method touching
   the old model.
-  Codec/parser library boundary: ``TrackingXmlParserStream``'s
   ``translateValueByType()`` bridges to ``TypedDataSchemaNode`` at exactly
   the one call into yangtools' ``XmlCodecFactory.codecFor()`` - see
   pattern 9's own code sample above, which is this exact method.

Pattern 10: the post-migration sweep
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After the bulk of LYV's migration landed, two follow-up commits swept the
whole project for ``instanceof DataSchemaCompat``/``.toDataSchemaNode()``
and ``instanceof EffectiveStatementEquivalent`` and found four and three
further call sites (respectively) where the bridge was no longer needed,
once the full picture of which statement kinds could actually reach that
code was known. ``ModulePrinter.doPrintMandatory()`` (shown in pattern
10's own code sample above) was one of them.

Rolling this out across repositories
--------------------------------------

Because a signature migration like ``loadRpc()``/``loadNotification()`` is
breaking for callers, treat it the same way you would any other breaking
API change in a multi-repository project:

-  Land the producing change (e.g. ``lighty-core``) and the consuming fix
   (e.g. ``lighty-netconf-simulator``) together, or at least make sure the
   consuming fix is ready before the producing change reaches a released
   version. A release of the producing module containing the new return
   types with no matching fix in the consuming module leaves that module's
   build broken.
-  Grep the downstream project for the old return type and every method
   that used to be called on it (in this case ``RpcDefinition``,
   ``NotificationDefinition``, and the accessor method names) before
   assuming a "self-contained" change in one repository is actually
   self-contained. The ``lighty-core`` worked example above is a sharper
   version of the same check: the grep can just as easily turn up "nobody
   else calls this" as "these three places call this" - in which case the
   method may not need migrating in place at all, it may need moving.
-  When rebasing a migration branch onto a base that has moved on, don't
   assume a clean rebase means nothing changed underneath you - check
   whether the code your branch touches still exists, still has the same
   name, and still lives in the same place. The ``lighty-netconf-simulator``
   worked example above is a case where it didn't: re-deriving the intent
   of the change and re-applying it to the surviving implementation was
   the right fix, not forcing the original diff through.

What's not covered yet
------------------------

Nothing known at the moment - ``lighty-core``, ``lighty-netconf-simulator``,
and LYV are all covered above. If you hit a pattern in your own project
that isn't captured here, add it rather than working around it silently;
that's the point of this being a living document.

References
-----------

-  `YANGTOOLS-1771 <https://lf-opendaylight.atlassian.net/browse/YANGTOOLS-1771>`__ -
   Remove ``model.api.UnknownSchemaNode``.
-  LIGHTY-444, LIGHTY-448, LIGHTY-449, LIGHTY-457 - the JIRA tickets this
   migration was tracked under in ``lighty-core``, ``lighty-netconf-simulator``,
   and LYV.
-  :ref:`yangtools-developer-guide`
