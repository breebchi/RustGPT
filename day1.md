
➜  ~ rustc --version
rustc 1.85.0 (4d91de4e4 2025-02-17)
➜  ~ cargo --version

cargo 1.85.0 (d73d2caf9 2024-12-31)
➜  ~ docker --version
Docker version 28.0.1, build 068a01e

➜  RustGPT git:(capstone) cargo test

➜  RustGPT git:(capstone) cargo test
    Updating crates.io index
  Downloaded byteorder v1.5.0
  Downloaded ppv-lite86 v0.2.20
  Downloaded rand_chacha v0.9.0
  Downloaded num-integer v0.1.46
  Downloaded autocfg v1.4.0
  Downloaded rand_core v0.9.3
  Downloaded quote v1.0.39
  Downloaded num-complex v0.4.6
  Downloaded unicode-ident v1.0.18
  Downloaded zerocopy-derive v0.7.35
  Downloaded num-traits v0.2.19
  Downloaded getrandom v0.3.1
  Downloaded matrixmultiply v0.3.9
  Downloaded proc-macro2 v1.0.94
  Downloaded rand_distr v0.5.1
  Downloaded rand v0.9.0
  Downloaded zerocopy v0.7.35
  Downloaded libm v0.2.15
  Downloaded rawpointer v0.2.1
  Downloaded zerocopy v0.8.23
  Downloaded syn v2.0.99
  Downloaded ndarray v0.16.1
  Downloaded libc v0.2.170
  Downloaded 23 crates (2.6 MB) in 2.30s
   Compiling proc-macro2 v1.0.94
   Compiling autocfg v1.4.0
   Compiling unicode-ident v1.0.18
   Compiling libc v0.2.170
   Compiling libm v0.2.15
   Compiling getrandom v0.3.1
   Compiling cfg-if v1.0.0
   Compiling byteorder v1.5.0
   Compiling zerocopy v0.8.23
   Compiling rawpointer v0.2.1
   Compiling num-traits v0.2.19
   Compiling matrixmultiply v0.3.9
   Compiling rand_core v0.9.3
   Compiling num-integer v0.1.46
   Compiling num-complex v0.4.6
   Compiling ndarray v0.16.1
   Compiling quote v1.0.39
   Compiling syn v2.0.99
   Compiling zerocopy-derive v0.7.35
   Compiling zerocopy v0.7.35
   Compiling ppv-lite86 v0.2.20
   Compiling rand_chacha v0.9.0
   Compiling rand v0.9.0
   Compiling rand_distr v0.5.1
   Compiling llm v0.1.0 (/Users/mahmoud/CodingAtHome/RustGPT)
    Finished `test` profile [unoptimized + debuginfo] target(s) in 8.33s
     Running unittests src/lib.rs (target/debug/deps/llm-c627f678c4f5608a)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running unittests src/main.rs (target/debug/deps/llm-7fd2c7320549736c)

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running tests/adam_test.rs (target/debug/deps/adam_test-c7f2875597c50446)

running 5 tests
test test_adam_step ... ok
test test_adam_with_zero_gradients ... ok
test test_adam_with_negative_gradients ... ok
test test_adam_initialization ... ok
test test_adam_multiple_steps ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running tests/embeddings_test.rs (target/debug/deps/embeddings_test-9ba1e2a7ddee5db8)

running 5 tests
test test_embeddings_creation ... ok
test test_embed_tokens ... ok
test test_max_sequence_length ... ok
test test_embedding_backwards ... ok
test test_positional_embeddings ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running tests/feed_forward_test.rs (target/debug/deps/feed_forward_test-8be939d8e63b0bb2)

running 3 tests
test test_feed_forward_forward ... ok
test test_feed_forward_with_different_sequence_lengths ... ok
test test_feed_forward_and_backward ... ok

test result: ok. 3 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running tests/llm_test.rs (target/debug/deps/llm_test-d04a2b685f90ded0)

running 4 tests
test test_llm_tokenize ... ok
test test_llm_predict ... ok
test test_llm_train ... ok
test test_llm_integration ... ok

test result: ok. 4 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s

     Running tests/output_projection_test.rs (target/debug/deps/output_projection_test-ecfc29a31b9fdca4)

running 5 tests
test test_output_projection_forward ... ok
test test_output_projection_creation ... ok
test test_output_projection_with_different_sequence_lengths ... ok
test test_output_projection_backward ... ok
test test_output_projection_training ... ok

test result: ok. 5 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

     Running tests/self_attention_test.rs (target/debug/deps/self_attention_test-55e8edf918405d88)

running 2 tests
test test_self_attention_forward ... ok
test test_self_attention_with_different_sequence_lengths ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s

     Running tests/transformer_test.rs (target/debug/deps/transformer_test-e4032a7fe062ab9d)

running 1 test
test test_transformer_block ... ok

test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.01s

     Running tests/vocab_test.rs (target/debug/deps/vocab_test-56f0411cd15cba1f)

running 2 tests
test test_vocab_default ... ok
test test_vocab_encode_decode ... ok

test result: ok. 2 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

   Doc-tests llm

running 0 tests

test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s

➜  RustGPT git:(capstone) cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.03s
     Running `target/debug/llm`

=== MODEL INFORMATION ===
Network architecture: Embeddings, TransformerBlock, TransformerBlock, TransformerBlock, OutputProjection

=== BEFORE TRAINING ===
Input: User: How do mountains form?
Output: what problem happened problem problem made well system happened Plants made electronics kilometers Plants Plants electronics rain press made Plants electronics time made electronics places Plants made electronics time made made made what Plants made made what Plants made Plants Plants electronics made Plants made shine made Plants time time made shine made Plants Plants made what Plants happened Plants happened Plants made Plants Plants made electronics happened Plants happened made time made

=== PRE-TRAINING MODEL ===
Pre-training on 25 examples for 100 epochs with learning rate 0.0005
Epoch 0: Loss = 6.2965
Epoch 1: Loss = 4.5054
Epoch 2: Loss = 3.7704
Epoch 3: Loss = 3.1923
Epoch 4: Loss = 2.6326
Epoch 5: Loss = 2.1082
Epoch 6: Loss = 1.6558
        Epoch 7: Loss = 1.6958
Epoch 8: Loss = 1.4737
Epoch 9: Loss = 1.2709
Epoch 10: Loss = 1.2563
Epoch 11: Loss = 1.4163
Epoch 12: Loss = 1.1107
Epoch 13: Loss = 0.7811
Epoch 14: Loss = 0.5426
Epoch 15: Loss = 0.4248
Epoch 16: Loss = 0.3636
Epoch 17: Loss = 0.2942
Epoch 18: Loss = 0.2257
Epoch 19: Loss = 0.1808
Epoch 20: Loss = 0.1526
Epoch 21: Loss = 0.1316
Epoch 22: Loss = 0.1166
Epoch 23: Loss = 0.1086
Epoch 24: Loss = 0.0977
Epoch 25: Loss = 0.0858
Epoch 26: Loss = 0.0774
Epoch 27: Loss = 0.0721
Epoch 28: Loss = 0.0660
Epoch 29: Loss = 0.0617
Epoch 30: Loss = 0.0574
Epoch 31: Loss = 0.0539
Epoch 32: Loss = 0.0504
Epoch 33: Loss = 0.0480
Epoch 34: Loss = 0.0451
Epoch 35: Loss = 0.0431
Epoch 36: Loss = 0.0408
Epoch 37: Loss = 0.0393
Epoch 38: Loss = 0.0374
Epoch 39: Loss = 0.0359
Epoch 40: Loss = 0.0345
Epoch 41: Loss = 0.0333
Epoch 42: Loss = 0.0321
Epoch 43: Loss = 0.0311
Epoch 44: Loss = 0.0301
Epoch 45: Loss = 0.0292
Epoch 46: Loss = 0.0283
Epoch 47: Loss = 0.0277
Epoch 48: Loss = 0.0268
Epoch 49: Loss = 0.0262
Epoch 50: Loss = 0.0255
Epoch 51: Loss = 0.0249
Epoch 52: Loss = 0.0243
Epoch 53: Loss = 0.0238
Epoch 54: Loss = 0.0233
Epoch 55: Loss = 0.0228
Epoch 56: Loss = 0.0223
Epoch 57: Loss = 0.0220
Epoch 58: Loss = 0.0215
Epoch 59: Loss = 0.0212
Epoch 60: Loss = 0.0208
Epoch 61: Loss = 0.0205
Epoch 62: Loss = 0.0201
Epoch 63: Loss = 0.0198
Epoch 64: Loss = 0.0194
Epoch 65: Loss = 0.0192
Epoch 66: Loss = 0.0189
Epoch 67: Loss = 0.0187
Epoch 68: Loss = 0.0184
Epoch 69: Loss = 0.0182
Epoch 70: Loss = 0.0180
Epoch 71: Loss = 0.0177
Epoch 72: Loss = 0.0175
Epoch 73: Loss = 0.0174
Epoch 74: Loss = 0.0171
Epoch 75: Loss = 0.0170
Epoch 76: Loss = 0.0167
Epoch 77: Loss = 0.0167
Epoch 78: Loss = 0.0165
Epoch 79: Loss = 0.0163
Epoch 80: Loss = 0.0162
Epoch 81: Loss = 0.0161
Epoch 82: Loss = 0.0159
Epoch 83: Loss = 0.0158
Epoch 84: Loss = 0.0156
Epoch 85: Loss = 0.0155
Epoch 86: Loss = 0.0153
Epoch 87: Loss = 0.0152
Epoch 88: Loss = 0.0151
Epoch 89: Loss = 0.0150
Epoch 90: Loss = 0.0148
Epoch 91: Loss = 0.0147
Epoch 92: Loss = 0.0146
Epoch 93: Loss = 0.0145
Epoch 94: Loss = 0.0144
Epoch 95: Loss = 0.0143
Epoch 96: Loss = 0.0142
Epoch 97: Loss = 0.0141
Epoch 98: Loss = 0.0140
Epoch 99: Loss = 0.0139

=== INSTRUCTION TUNING ===
Instruction tuning on 53 examples for 100 epochs with learning rate 0.0001
Epoch 0: Loss = 7.4130
Epoch 1: Loss = 5.5273
Epoch 2: Loss = 5.0893
Epoch 3: Loss = 4.8639
Epoch 4: Loss = 4.7042
Epoch 5: Loss = 4.5722
Epoch 6: Loss = 4.4532
Epoch 7: Loss = 4.3383
Epoch 8: Loss = 4.2271
Epoch 9: Loss = 4.1124
Epoch 10: Loss = 4.0032
Epoch 11: Loss = 3.9133
Epoch 12: Loss = 3.8212
Epoch 13: Loss = 3.7625
Epoch 14: Loss = 3.7167
Epoch 15: Loss = 3.5685
Epoch 16: Loss = 3.4941
Epoch 17: Loss = 3.3888
Epoch 18: Loss = 3.2915
Epoch 19: Loss = 3.2018
Epoch 20: Loss = 3.1279
Epoch 21: Loss = 3.0582
Epoch 22: Loss = 2.9949
Epoch 23: Loss = 2.9342
Epoch 24: Loss = 2.8568
Epoch 25: Loss = 2.7855
Epoch 26: Loss = 2.6918
Epoch 27: Loss = 2.6202
Epoch 28: Loss = 2.5693
Epoch 29: Loss = 2.5791
Epoch 30: Loss = 2.5586
Epoch 31: Loss = 2.4721
Epoch 32: Loss = 2.3895
Epoch 33: Loss = 2.3438
Epoch 34: Loss = 2.2482
Epoch 35: Loss = 2.1932
Epoch 36: Loss = 2.1144
Epoch 37: Loss = 2.0704
Epoch 38: Loss = 2.0419
Epoch 39: Loss = 2.0040
Epoch 40: Loss = 1.9617
Epoch 41: Loss = 1.9149
Epoch 42: Loss = 1.8826
Epoch 43: Loss = 1.8090
Epoch 44: Loss = 1.7527
Epoch 45: Loss = 1.7239
Epoch 46: Loss = 1.7156
Epoch 47: Loss = 1.6498
Epoch 48: Loss = 1.6378
Epoch 49: Loss = 1.6036
Epoch 50: Loss = 1.5472
Epoch 51: Loss = 1.4877
Epoch 52: Loss = 1.4512
Epoch 53: Loss = 1.4032
Epoch 54: Loss = 1.3690
Epoch 55: Loss = 1.3245
Epoch 56: Loss = 1.2947
Epoch 57: Loss = 1.2700
Epoch 58: Loss = 1.2471
Epoch 59: Loss = 1.2365
Epoch 60: Loss = 1.1906
Epoch 61: Loss = 1.1562
Epoch 62: Loss = 1.1449
Epoch 63: Loss = 1.1285
Epoch 64: Loss = 1.0978
Epoch 65: Loss = 1.0744
Epoch 66: Loss = 1.0745
Epoch 67: Loss = 1.0380
Epoch 68: Loss = 0.9988
Epoch 69: Loss = 0.9553
Epoch 70: Loss = 0.9310
Epoch 71: Loss = 0.9106
Epoch 72: Loss = 0.8923
Epoch 73: Loss = 0.8659
Epoch 74: Loss = 0.8503
Epoch 75: Loss = 0.8469
Epoch 76: Loss = 0.8139
Epoch 77: Loss = 0.7932
Epoch 78: Loss = 0.7769
Epoch 79: Loss = 0.7706
Epoch 80: Loss = 0.7515
Epoch 81: Loss = 0.7681
Epoch 82: Loss = 0.7538
Epoch 83: Loss = 0.7289
Epoch 84: Loss = 0.7195
Epoch 85: Loss = 0.6919
Epoch 86: Loss = 0.6640
Epoch 87: Loss = 0.6484
Epoch 88: Loss = 0.6325
Epoch 89: Loss = 0.6229
Epoch 90: Loss = 0.6059
Epoch 91: Loss = 0.5932
Epoch 92: Loss = 0.5808
Epoch 93: Loss = 0.5658
Epoch 94: Loss = 0.5505
Epoch 95: Loss = 0.5453
Epoch 96: Loss = 0.5373
Epoch 97: Loss = 0.5280
Epoch 98: Loss = 0.5806
Epoch 99: Loss = 0.6384

=== AFTER TRAINING ===
Input: User: How do mountains form?
Output: Assistant : Mountains are formed through tectonic forces or volcanism over long geological time periods </s>
======================


--- Interactive Mode ---
Type a prompt and press Enter to generate text.
Type 'exit' to quit.

Enter prompt: 