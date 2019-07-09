Data access provided by the simulator interface (almost all the data is owned by the runner or a higher entity):
```
        //! Handles logging.
        FILE                               *fplog;
        //! Handles communication.
        t_commrec                          *cr;
        //! Coordinates multi-simulations.
        const gmx_multisim_t               *ms;
        //! Handles logging.
        const MDLogger                     &mdlog;
        //! Count of input file options.
        int                                 nfile;
        //! Content of input file options.
        const t_filenm                     *fnm;
        //! Handles writing text output.
        const gmx_output_env_t             *oenv;
        //! Contains command-line options to mdrun.
        const MdrunOptions                 &mdrunOptions;
        //! Whether the simulation will start afresh, or restart with/without appending.
        StartingBehavior                    startingBehavior;
        //! Handles virtual sites.
        gmx_vsite_t                        *vsite;
        //! Handles constraints.
        Constraints                        *constr;
        //! Handles enforced rotation.
        gmx_enfrot                         *enforcedRotation;
        //! Handles box deformation.
        BoxDeformation                     *deform;
        //! Handles writing output files.
        IMDOutputProvider                  *outputProvider;
        //! Contains user input mdp options.
        t_inputrec                         *inputrec;
        //! The Interactive Molecular Dynamics session.
        ImdSession                         *imdSession;
        //! The pull work object.
        pull_t                             *pull_work;
        //! The coordinate-swapping session.
        t_swap                             *swap;
        //! Full system topology.
        gmx_mtop_t                         *top_global;
        //! Helper struct for force calculations.
        t_fcdata                           *fcd;
        //! Full simulation state (only non-nullptr on master rank).
        t_state                            *state_global;
        //! History of simulation observables.
        ObservablesHistory                 *observablesHistory;
        //! Atom parameters for this domain.
        MDAtoms                            *mdAtoms;
        //! Manages flop accounting.
        t_nrnb                             *nrnb;
        //! Manages wall cycle accounting.
        gmx_wallcycle                      *wcycle;
        //! Parameters for force calculations.
        t_forcerec                         *fr;
        //! Data for energy output.
        gmx_enerdata_t                     *enerd;
        //! Schedule of force-calculation work each step for this task.
        PpForceWorkload                    *ppForceWorkload;
        //! Parameters for replica exchange algorihtms.
        const ReplicaExchangeParameters    &replExParams;
        //! Parameters for membrane embedding.
        gmx_membed_t                       *membed;
        //! Manages wall time accounting.
        gmx_walltime_accounting            *walltime_accounting;
        //! Registers stop conditions
        std::unique_ptr<StopHandlerBuilder> stopHandlerBuilder;
        //! Whether we're doing a rerun.
        bool                                doRerun;
```

Data access added to the simulator interface during modular simulator series of change:
```
        //! Kinetic energy data.
        gmx_ekindata_t                     *ekind;
```
* Instead of creating the `gmx_ekindata_t` object in `do_md`, `do_rerun`, and `do_mimic` separately, the creation (and ownership) was moved to the runner in [I995d1465](https://gerrit.gromacs.org/q/I995d14652dae25bcbcaa0a75437382a053e76f74,n,z).