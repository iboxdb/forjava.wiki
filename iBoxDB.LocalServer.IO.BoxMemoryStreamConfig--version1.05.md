                // iBoxDB.LocalServer.IO.BoxMemoryStreamConfig using single ByteBuffer, so it's not thread-safe    
                // the following using byte[], it's thread-safe, test example:[[Benchmark with MongoDB]]
           public static class BoxMemoryStreamConfig_V11 extends DataBaseConfig {

			private class BStream implements Stream {

				@Override
				public void Dispose() {
				}

				@Override
				public void Flush() {
				}

				@Override
				public long Length() {
					return buffer.length;
				}

				@Override
				public void SetLength(long value) {
					if (value >= Integer.MAX_VALUE) {
						throw new RuntimeException(Long.toString(value));
					}
					if (value > buffer.length) {
						byte[] bf = new byte[(int) value];
						System.arraycopy(buffer, 0, bf, 0, buffer.length);
						buffer = bf;
					}
				}

				private int pos;

				@Override
				public long Position() {
					return pos;
				}

				@Override
				public void Position(long position) {
					if (position >= Integer.MAX_VALUE) {
						throw new RuntimeException(Long.toString(position));
					}
					pos = (int) position;
				}

				@Override
				public int Read(byte[] rbuffer, int offset, int count) {
					System.arraycopy(buffer, pos, rbuffer, offset, count);
					pos += count;
					return count;
				}

				@Override
				public void Write(byte[] wbuffer, int offset, int count) {
					System.arraycopy(wbuffer, offset, buffer, pos, count);
					pos += count;
				}
			}

			private byte[] buffer = new byte[0];

			public BoxMemoryStreamConfig_V11() {
				this.FileIncSize = 1024 * 1024 * 10;
			}

			@Override
			public Stream CreateStream(String path, FileAccess access) {
				return new BStream();
			}

			@Override
			public boolean ExistsStream(String path) {
				return false;
			}

			@Override
			public SwapType GetSwapType() {
				return SwapType.None;
			}

		}

