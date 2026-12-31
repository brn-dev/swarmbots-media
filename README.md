# SwarmBots media

Selected simulations for the [SwarmBots project website](https://swarmbots.dev/). The website build checks out a specific revision of this repository and publishes `demos/` as `media/`. The training package contains none of these assets.

The videos show individual episodes. For success rates across held-out starting assemblies, see [Table 5.2 of the thesis](https://dominikbaron.eu/thesis/MSc%20Thesis.pdf#page=64). The recordings alone do not identify the training seed.

- `wall` shows TMASAC crossing a partially observed wall.
- `opening` shows TMASAC with sLSTM finding an opening.
- The number is the module count. Suffixes distinguish alternative examples.
- Final checkpoints trained for 100,000,768 steps, except `wall-5` at 150,001,664 steps.

Each silent MP4 preserves the original 720p H.264 frames and has a matching WebP preview.

The four- and five-robot FindOpening clips use the same checkpoint from training run `2026-07-22_22-20-32`. The five-robot clip shows a successful episode with deterministic actions (rollout seed `2000076`, world 1).

| Clip | Original recording |
| --- | --- |
| wall-5 | `po_wall_tmasac_5_agents_model_150001664_steps_final_ep_0_world_0-ep_rew=18.8057.mp4` |
| opening-10 | `find_opening_slstm_tmasac_10_agents_model_100000768_steps_final_ep_0_world_0-ep_rew=17.3122.mp4` |
| opening-2 | `find_opening_slstm_tmasac_2_agents_model_100000768_steps_final_ep_0_world_0-ep_rew=17.6805.mp4` |
| opening-4 | `find_opening_slstm_tmasac_4_agents_model_100000768_steps_final_ep_0_world_0-ep_rew=17.6410.mp4` |
| opening-5 | `find_opening_slstm_tmasac_5_agents_model_100000768_steps_final_ep_1_world_1-ep_rew=16.4951.mp4` |
| opening-6 | `find_opening_slstm_tmasac_6_agents_model_100000768_steps_final_ep_2_world_2-ep_rew=15.2893.mp4` |
| opening-8 | `find_opening_slstm_tmasac_8_agents_model_100000768_steps_final_ep_2_world_2-ep_rew=17.8909.mp4` |
| wall-10-b | `po_wall_tmasac_10_agents_model_100000768_steps_final_ep_2_world_2-ep_rew=17.7431.mp4` |
| wall-2 | `po_wall_tmasac_2_agents_model_100000768_steps_final_ep_2_world_2-ep_rew=19.3373.mp4` |
| wall-4 | `po_wall_tmasac_4_agents_model_100000768_steps_final_ep_1_world_1-ep_rew=19.0936.mp4` |
| wall-6 | `po_wall_tmasac_6_agents_model_100000768_steps_final_ep_0_world_0-ep_rew=18.1464.mp4` |
| wall-8 | `po_wall_tmasac_8_agents_model_100000768_steps_final_ep_0_world_0-ep_rew=18.9906.mp4` |
| opening-10-b | `find_opening_slstm_tmasac_10_agents_model_100000768_steps_final_ep_1_world_1-ep_rew=15.7461.mp4` |
| wall-10 | `po_wall_tmasac_10_agents_model_100000768_steps_final_ep_1_world_1-ep_rew=17.1924.mp4` |
| wall-10-c | `po_wall_tmasac_10_agents_model_100000768_steps_final_ep_2_world_2-ep_rew=18.9808.mp4` |
